### 层次式连接push汇总
本次push与12.12上传值yeongchingtarn的levelpbft分支，主要解决了层次式peer连接问题，大体思想，请参看[层次式连接](https://github.com/Agzs/geth-pbft-study/wiki/%E5%B1%82%E6%AC%A1%E5%BC%8F%E8%BF%9E%E6%8E%A5)

### 1. eth/handler.go
1) 修改genesis的检查条件。只有标识为当前层的peer进行genesis和header检查，用于后期区块的同步。其他类型的标识不需要进行区块同步等操作，所以不需要进行检查，但是需要注意peer.fd的设置，否则`new(big.Int).Set(p.td)`会引发空指针错误。

### 2. eth/peer.go

### 3. eth/sync.go

### 4. internal/web3ext/web3ext.go

### 5. node/api.go

### 6. p2p/peer.go

### 7. p2p/server.go

### 8. p2p/discover/node.go