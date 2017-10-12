##pbft开发笔记
注释采用//=> --Agzs，所以在vscode中搜索--Agzs或//=>可以查看我的修改。
### [2017/10/12]

#### 1、consensus/pbft/pbft-core.go
* 注释`internalLock sync.Mutex`，在`fabric`中没有任何使用情况。

* 在pbftCore结构体中添加`PBFT`中的`signer`、`signFn`、`lock`三个变量，用于保存签名函数(用于viewChange)。

* 修改PrePrepare中的`BatchDigest -> BlockHash`和`RequestBatch -> Block`

#### 2、consensus/pbft/pbft.go
* 改写`sigHash()`函数，添加`types.ViewChange`参数，使其可以根据`nil`同时处理`types.Header`和`types.ViewChange`

* 在`Authorize()`函数中，添加对`pbftCore.signer`和`pbftCore.signFn`的赋值，同样用于后期`viewChange.go`中`sign()`函数对于`viewChange`签名。

* 增加`ecrecoverFromSignature(viewchange)`函数，用于从`viewchange.Signature`中恢复`signer`

* 增加`pbftCore`方法`verifyViewChangeSig(viewchange)`，用于验证`viewchange`的签名，比较`viewchange.Signer`和调用`ecrecoverFromSignature(viewchange)`获取的`signer`是否相同。

#### 3、eth/backend.go
在`StratMining()`中仿照`clique`添加`PBFT`分支操作

#### 4、eth/downloader/downloader.go
若提示错误如下：
```
file: 'file:///home/zhiguo/go/src/github.com/yeongchingtarn/geth-pbft/eth/downloader/downloader.go'
severity: 'Error'
message: 'cannot use headerInMeter (type "github.com/ethereum/go-ethereum/vendor/github.com/rcrowley/go-metrics".Meter) as type "github.com/rcrowley/go-metrics".Meter in argument to d.deliver:
	"github.com/ethereum/go-ethereum/vendor/github.com/rcrowley/go-metrics".Meter does not implement "github.com/rcrowley/go-metrics".Meter (wrong type for Snapshot method)
		have Snapshot() "github.com/ethereum/go-ethereum/vendor/github.com/rcrowley/go-metrics".Meter
		want Snapshot() "github.com/rcrowley/go-metrics".Meter'
at: '1471,2'
source: ''
```
解决方法：找到`github.com/ethereum/go-ethereum/vendor`，删除`vendor`文件即可

#### 5、eth/handler.go
将`pm.peers`更改为`pm.peerSet.peers`，因为在`pm`中存在`peers`成员变量，而`pm.peers`中也存在`peers`成员变量，若`=>p`表示`包含关系`，则`peer`=>`peers`=>`peerSet`=>`pm`,`SendMsg(msg)`是`peer`的方法，不是`peerSet`的方法。

#### 6、consensus/pbft/viewchange.go
* 修改`processNewView2()`中存在的一些已知错误，可通过vscode查找`=>`查看

* 改写所有的`instance.sign(vc)`和`instance.verify(vc)`的调用，可参考代码中的注释

#### 7、core/types/pbft_messages.go
* 在`ViewChange`结构体中添加`Signer`成员变量和其相应的方法，保存`viewchange`的签名者，用于后期验证签名时进行比较。

#### summary
* 根据vscode提示的一些已知错误，进行修改。

* 重写viewchange中用到的sign和verify

大体思路：参照`clique`中的`sign`和`verify`函数进行仿写，由于`clique`中的`sign`只有授权节点可调用，并且作为`clique`的成员变量`signFn`保存起来，而在`pbft`中，`viewchange`的涉及这两个函数的调用发生在`pbftCore`的方法中，所以目前将`pbft`和`pbftCore`中都增加`signer`和`signFn`成员变量；由于后期需要验证签名，`clique`是通过恢复`signer`，验证`signer`来验证签名的，但是涉及到`snapshot`(该机制尚未深究)，目前验证签名的方法是：在`viewchange`中增加`signer`成员变量，在`signer`签名之前将`signer`保存到`viewchange`中，将其作为一部分进行签名，后期通过具体的签名恢复`signer`，比较这两个signer是否相同来验证签名。注：具体的签名恢复`signer`算法直接调用了`clique`中的方法，尚未验证和测试。
