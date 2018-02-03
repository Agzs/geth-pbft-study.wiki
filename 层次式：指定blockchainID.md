### 链号设置
注：2018.02.03 push 到 levelpbft

大体思路：类似于`networkid`一样，在命令行运行`geth`时，指定命令参数选项‘--blockchainid'指定链号

### 1、cmd/geth/main.go 
添加`utils.BlockchainIdFlag`,增添命令参数选项

### 2、cmd/geth/misccmd.go 
添加`eth.DefaultConfig.BlockchainId`，便于在`geth version`显示`BlockchainID`

### 3、cmd/geth/usage.go 
添加`utils.BlockchainIdFlag`,便于在`geth --help`显示`BlockchainID`的使用

### 4、cmd/utils/flags.go 
对`BlockchainIdFlag`进行定义，包括`Name`,`Usage`和`Value`属性；同时添加设置`blockchainID`的操作

### 5、eth/backend.go 
在`Ethereum`结构体中添加`id`属性，相应的修改`Ethereum`初始化中和`blockchainID`相关的操作

### 6、eth/config.go 
在`DefaultConfig`结构体中添加`BlockchainId`属性，默认值为0;在`Config`结构体中添加`BlockchainId`属性

### 7、eth/handler.go 
在`ProtocolManager`结构体中添加`BlockchainId`属性，相应的修改`ProtocolManager`初始化中和`blockchainID`相关的操作

在`handle(p *peer)`函数中调用`p.Handshake()`时，添加`blockchainID`，若是同层节点间连接，必须进行验证`blockchainID`是否一致;

在`EthNodeInfo`结构体中添加`BlockchainId`属性，便于在运行中通过`admin.nodeInfo`进行查看时可查看`BlockchainId`

### 8、eth/peer.go
在`Handshake()`函数中，添加`blockchainID`，若是同层节点间连接，必须进行验证`blockchainID`是否一致;

### 9、eth/protocol.go
定义`ErrBlockchainIdMismatch`，用于`blockchainID`不一致时，输出错误提示

