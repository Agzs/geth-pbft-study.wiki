### 同步区块模式问题

signer1成功挖出区块1：
```go
INFO [11-05|20:53:51] recvCommit(1) --executeOutstanding() 
INFO [11-05|20:53:51] execDoneSync() 
2017/11/05 20:53:51 Replica 0 had execDoneSync called, flagging ourselves as out of date
2017/11/05 20:53:51 Replica 0 attempting to executeOutstanding
2017/11/05 20:53:51 Replica 0 certstore map[{v:0 n:3}:0xc436d02720]
INFO [11-05|20:53:51] execDoneSync() end 
2017/11/05 20:53:51 Replica 0 has no targets to attempt state transfer to, delaying
INFO [11-05|20:53:51] retryStateTransfer() end 
INFO [11-05|20:53:51] recvCommit(2) --send execDoneEvent 
INFO [11-05|20:53:51] recvCommit(3) --finished 
INFO [11-05|20:53:51] Successfully sealed new block            number=1 hash=a7c286…300942

...
INFO [11-05|20:53:51] 🔨 mined potential block                  number=1 hash=a7c286…300942

...
INFO [11-05|20:53:51] Commit new mining work                   number=2 txs=0 uncles=0 elapsed=437.671µs
```
但是，其他signer却提示：
```go
INFO [11-05|20:53:51] recvCommit(1) --executeOutstanding() 
INFO [11-05|20:53:51] execDoneSync() 
2017/11/05 20:53:51 Replica 1 had execDoneSync called, flagging ourselves as out of date
2017/11/05 20:53:51 Replica 1 attempting to executeOutstanding
2017/11/05 20:53:51 Replica 1 certstore map[{v:0 n:3}:0xc4368ab860]
INFO [11-05|20:53:51] execDoneSync() end 
2017/11/05 20:53:51 Stopping timer
INFO [11-05|20:53:51] send commit_message to pm.pbftmanager.Queue() 
2017/11/05 20:53:51 Replica 1 has no targets to attempt state transfer to, delaying
INFO [11-05|20:53:51] retryStateTransfer() end 
INFO [11-05|20:53:51] recvCommit(2) --send execDoneEvent 
INFO [11-05|20:53:51] Read the next message from the remote peer in pm.handleMsg() 
INFO [11-05|20:53:51] handleMsg() ---NewBlockMsg----------- 
INFO [11-05|20:53:51] Read the next message from the remote peer in pm.handleMsg() 
INFO [11-05|20:53:51] handleMsg() ---NewBlockHashesMsg----------- 
WARN [11-05|20:53:51] Discarded bad propagated block           number=1 hash=a7c286…300942
INFO [11-05|20:53:52] Read the next message from the remote peer in pm.handleMsg() 
INFO [11-05|20:53:52] handleMsg() ---NewBlockMsg----------- 
WARN [11-05|20:53:52] Discarded bad propagated block           number=1 hash=a7c286…300942
```

* 原因

```go
func NewProtocolManager(config *params.ChainConfig, mode downloader.SyncMode, networkId uint64, maxPeers int, mux *event.TypeMux, txpool txPool, engine consensus.Engine, blockchain *core.BlockChain, chaindb ethdb.Database) (*ProtocolManager, error) {
	// Create the protocol manager with the base fields
	manager := &ProtocolManager{
		...
	}

	...
	// Figure out whether to allow fast sync or not
	if mode == downloader.FastSync && blockchain.CurrentBlock().NumberU64() > 0 {
		log.Warn("Blockchain not empty, fast sync disabled")
		mode = downloader.FullSync
	}
	if mode == downloader.FastSync {
		manager.fastSync = uint32(1)
	}

	...
	inserter := func(blocks types.Blocks) (int, error) {
		// If fast sync is running, deny importing weird blocks
		if atomic.LoadUint32(&manager.fastSync) == 1 {
			log.Warn("Discarded bad propagated block", "number", blocks[0].Number(), "hash", blocks[0].Hash())
			return 0, nil
		}
		atomic.StoreUint32(&manager.acceptTxs, 1) // Mark initial sync done on any fetcher import
		return manager.blockchain.InsertChain(blocks)
	}
	manager.fetcher = fetcher.New(blockchain.GetBlockByHash, validator, manager.BroadcastBlock, heighter, inserter, manager.removePeer)

	return manager, nil
}
```
manager.fastSync被设置为1了，所以提示`Discarded bad propagated block`

* 解决方法

目前正在解决中。。。