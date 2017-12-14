### 层次式连接push汇总
本次push与12.12上传值yeongchingtarn的levelpbft分支，主要解决了层次式peer连接问题，大体思想，请参看[层次式连接](https://github.com/Agzs/geth-pbft-study/wiki/%E5%B1%82%E6%AC%A1%E5%BC%8F%E8%BF%9E%E6%8E%A5)

### 1. eth/handler.go
1）在`handle(p *peer)`函数中，修改`genesis`的检查条件。只有标识为当前层的`peer`进行`genesis`和`header`检查，用于后期区块的同步。其他类型的标识不需要进行区块同步等操作，所以不需要进行检查，但是需要注意`peer.fd`的设置，否则`new(big.Int).Set(p.td)`会引发空指针错误。

2）在`handle(p *peer)`函数中，`peer`成功连接后，添加对新连接的`peer`发送当前`peer`的`enode`的操作，该操作用于解决两组节点（每组节点个数大于2,且两两互联）间的连接问题。

3）在`handleMsg()`函数中，由于peer的新添加了标识成员变量，和enode共同起作用，所以修改和peer增删相关的enode的类型，其他操作维持原状。

4）修改 block、Tx、PbftMessage 消息广播的条件

在`BroadcastBlock()`函数中，修改`sendNewblock()`函数被调用的条件，即仅向同层的peer广播区块，同层peer包含同层普通节点

在`BroadcastTx()`函数中，修改`sendTransactions()`函数被调用的条件，即仅向同层的peer广播交易，同层peer包含同层普通节点

在`BroadcastMsg()`函数中，修改`sendMsg()`函数被调用的条件，即仅向同层的peer广播共识消息，不包含同层普通节点

5）在`BroadcastAddPeers()`中设置消息的发送条件，以及相应的设置标识，遵循以下规则：
* 若新添加的消息为上层peer的enode，则仅在本层peer间广播，不包含同层普通节点
* 若新添加的消息为本层peer的enode，须广播给所有层的peer，该操作需要进一步判断peer的标识
    * 若要广播给下层peer，假设为p2，需要将标识设置为上层标识，标识该enode是p2的上层节点
    * 若要广播给本层peer，假设为p0，需要将标识设置为本层标识，标识该enode是p0的同层节点
    * 若要广播给上层peer，假设为p1，需要将标识设置为下层标识，标识该enode是p1的下层节点
    * 若要广播给同层普通peer，假设为p3，需要将标识设置为上层标识，标识该enode是p3的同层普通节点
* 若新添加的消息为下层peer的enode，则仅在本层peer间广播，不包含同层普通节点
* 若新添加的消息为本层的普通peer的enode，则仅在本层peer间广播，包含同层普通节点

6）在`BroadcastRemovePeers()`中设置消息的发送条件，同（5）

### 2. eth/peer.go
1）修改`enode`结构体类型为`URLFlag`，涉及`SendAddPeerMsg()`和`SendRemovePeerMsg()`函数

2）为`peer`结构体添加`peerFlag`成员，用于标识`peer`，该变量的初始化在`newPeer()`函数中，通过`GetPeerFlag()`函数赋值，实际上就是`conn`中的`NodeFlag`

### 3. eth/sync.go

在`txsyncLoop()`函数中，修改`SendTransactions()`触发的条件，即仅向同层peer广播交易，包括同层普通节点。

### 4. internal/web3ext/web3ext.go
修改`Admin_JS`中的`admin_addPeer`和`admin_removePeer`的参数个数，由1改为2.

### 5. node/api.go
1）重新定义`enode`结构体类型，将原先的string类型修改为`URLFlag`类型，如下：
```go
type URLFlag struct {
	Enode *string // url <=> enode
	Flag  uint64  // mark node and peer
}
```
同时，修改与其相关的增删改查操作，以及addPeer和removePeer操作

2）定义`SelfNode`，用于连接建立后，向新连接的`peer`广播自身的`enode`

### 6. p2p/peer.go
1）定义四种类型的标识，及其相对应的含义，如下：
```go
const (
	// mark peer's level --Agzs 12.7
	CurrentLevelPeer         = 0x00
	LowLevelPeer             = 0x01
	UpperLevelPeer           = 0x02
	CurrentLevelOrdinaryPeer = 0x03 // mark ordinary peer in one blockchain system. --Agzs
)

var CurrentLevelPeerStr string = "Current Level Peer, brother"
var LowLevelPeerStr string = "Low Level Peer, child"
var UpperLevelPeerStr string = "Upper Level Peer, parent"
var CurrentLevelOrdinaryPeerStr string = "Current Level Ordinary Peer, brother"
```
同时为这些变量设置`Set`和`Get`操作

2）为`protoHandshake`添加`NodeFlag`成员，用于传递peer标识

3）为`peerInfo`添加`Flag`标识，用于执行`admin.peers`操作后，能形象展现连接中的标识信息

### 7. p2p/server.go
1）在`conn`的结构体中添加`nodeFlag`成员变量，用于在`node`和`peer`之间传递标识，其中`node`是指`enode`解析出的 node ，`peer`是指能发送各种消息的peer实例。

2）在`setupConn()`函数中，修改`protocol handshake`过程中用到的`ourhandshake`，为其添加`NodeFlag`成员，并根据参数设置相应的标识，用于将当前peer所扮演的标识传递给对方；同时通过`handshake`操作设置己方的`NodeFlag`，解决双方`peer`标识问题

3) 添加`IsSelfNode`全局变量，用于获取自身的`enode`，该过程需要获取本地的IP地址，IP地址通过访问`google.com`的反馈获得，如下：
```go
func localAddr() string {
	conn, err := net.Dial("udp", "google.com:80")
	if err != nil {
		log.Warn(err.Error())
		return ""
	}
	defer conn.Close()
	return conn.LocalAddr().String()
}
```

### 8. p2p/discover/node.go

为`Node`添加`Flag`成员，用于保存`admin.addPeer("signer_enode", X)"中的标识”X“，并在`NewNode()`函数中为其初始化为`0`，注意，此处的0不能用`p2p.CurrentLevelPeer`替代，否则会导致循环导包问题，后期如果修改`p2p.CurrentLevelPeer`标识的话，切记此处须修改