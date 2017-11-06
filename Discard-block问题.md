### 1、同步区块模式问题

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
manager.fastSync被设置为1了，所以提示`Discarded bad propagated block`，测试clique的时候，遇到同样的问题。

具体原因未知，但是在clique中任意两个点运行`admin.addPeer()`，两两互联后，该问题消失。

后继续查找原因，发现`pbft`中使用了clique中的`snap.Recents`，该变量用于标记最近签名的`signer`，如果该`signer`近期签过名，后期便不能再次签名，会返回`errUnauthorized`，主要有以下三个地方存在这个问题：
```go
func (c *PBFT) verifySeal(chain consensus.ChainReader, header *types.Header, parents []*types.Header) error {
	...
	// for seen, recent := range snap.Recents {
	// 	if recent == signer {
	// 		// Signer is among recents, only fail if the current block doesn't shift it out
	// 		if limit := uint64(len(snap.Signers)/2 + 1); seen > number-limit {
	// 			return errUnauthorized
	// 		}
	// 	}
	// }
	// Ensure that the difficulty corresponds to the turn-ness of the signer
	inturn := snap.inturn(header.Number.Uint64(), signer)
	if inturn && header.Difficulty.Cmp(diffInTurn) != 0 {
		return errInvalidDifficulty
	}
	if !inturn && header.Difficulty.Cmp(diffNoTurn) != 0 {
		return errInvalidDifficulty
	}
	return nil
}
```
```go
func (c *PBFT) Seal(chain consensus.ChainReader, block *types.Block, stop <-chan struct{}) (*types.Block, error) {
	...
	//=> --Agzs
	// // If we're amongst the recent signers, wait for the next block
	// for seen, recent := range snap.Recents {
	// 	if recent == signer {
	// 		// Signer is among recents, only wait if the current block doesn't shift it out
	// 		if limit := uint64(len(snap.Signers)/2 + 1); number < limit || seen > number-limit {
	// 			log.Info("Signed recently, must wait for others")
	// 			<-stop
	// 			return nil, nil
	// 		}
	// 	}
	// }

	// Sweet, the protocol permits us to sign the block, wait for our time
	delay := time.Unix(header.Time.Int64(), 0).Sub(time.Now())
	if header.Difficulty.Cmp(diffNoTurn) == 0 {
		// It's not our turn explicitly to sign, delay it a bit
		wiggle := time.Duration(len(snap.Signers)/2+1) * wiggleTime
		delay += time.Duration(rand.Int63n(int64(wiggle)))

		log.Trace("Out-of-turn signing requested", "wiggle", common.PrettyDuration(wiggle))
	}
	log.Trace("Waiting for slot to sign and propagate", "delay", common.PrettyDuration(delay))

	select {
	// case <-stop:
	// 	return nil, nil
	case <-time.After(delay):
	}
	// Sign all the things!
	sighash, err := signFn(accounts.Account{Address: signer}, sigHash(header, nil).Bytes()) //=> TODO. --Agzs
	if err != nil {
		return nil, err
	}
	copy(header.Extra[len(header.Extra)-extraSeal:], sighash)

	///        return block.WithSeal(header), nil
	///     TODO: start PBFT consensus with the signed candidate block. --Zhiguo
	newBlock := block.WithSeal(header)
	//preprepare := blockToPrePrepare(newBlock)
	//c.pbft.sendPrePrepare(preprepare)

	c.pbft.recvRequestBlock(newBlock) //=> this is starting PBFT. --Agzs
	//=> c.pbft.sendPrePrepare(newBlock)

	/// TODO: wait until the commit messages are received by 2/3 PBFT nodes, then return the block --Zhiguo
	select {
	case <-stop:
		log.Info("Stop PBFT algorithm!")
		return nil, nil
	case <-c.finishedChan:
		//c.pbft.lastExec = newBlock.Header().Number.Uint64() //=>TODO. lastExec. --Agzs
		return newBlock, nil
	}

	///        return nil, nil

}
```
```go
func (s *Snapshot) apply(headers []*types.Header) (*Snapshot, error) {
	...
		// for _, recent := range snap.Recents {
		// 	if recent == signer {
		// 		return nil, errUnauthorized
		// 	}
		// }
	...
}

```
由于返回了`errUnauthorized`，其后语句无法正常进行，所以会造成该错误。

* 解决方法

注释掉上述三个地方的`snap.Recents`中返回`errUnauthorized`的for循环，如上所示。



### 2、权限问题

在**问题1没解决**的基础上，猜想问题1解决后，该问题应该会解决。

关闭各终端，然后重新运行geth，又遇到新问题：

signer1报错：
```go
INFO [11-06|10:57:37] Successfully sealed new block            number=2 hash=205067…39e5d8
INFO [11-06|10:57:37] 🔨 mined potential block                  number=2 hash=205067…39e5d8
ERROR[11-06|10:57:37] Failed to prepare header for mining      err=unauthorized
```
signer2报错，其他signer类似：
```go
INFO [11-06|10:57:37] Imported new chain segment               blocks=1 txs=0 mgas=0.000 elapsed=220.297µs mgasps=0.000 number=2 hash=205067…39e5d8
ERROR[11-06|10:57:37] Failed to prepare header for mining      err=unauthorized
```
如果正常的话，signer2应该import的blocks的数目为2，并且signer1不会出现未授权情况。

**测试clique正常运行情况**：

signer1运行结果：
```go
> miner.start()
INFO [11-06|11:10:10] Transaction pool price threshold updated price=18000000000
INFO [11-06|11:10:10] Starting mining operation 
null
> INFO [11-06|11:10:10] Commit new mining work                   number=22 txs=0 uncles=0 elapsed=113.333µs
INFO [11-06|11:10:10] Successfully sealed new block            number=22 hash=af7e9b…d34f0c
INFO [11-06|11:10:10] 🔨 mined potential block                  number=22 hash=af7e9b…d34f0c
INFO [11-06|11:10:10] Commit new mining work                   number=23 txs=0 uncles=0 elapsed=408.973µs
> admin.addPeer("enode://996058eac555decf228b31699553d28fb1f65fb116f6d98b18b9f42d4d65498a4f9db808ace34211e3b7fad627f028f6c7fdd39b745aa3cdca2ca367ac51b362@127.0.0.1:2000")
INFO [11-06|11:10:20] Successfully sealed new block            number=23 hash=0c3286…2bd8eb
INFO [11-06|11:10:20] 🔨 mined potential block                  number=23 hash=0c3286…2bd8eb
INFO [11-06|11:10:20] Commit new mining work                   number=24 txs=0 uncles=0 elapsed=391.673µs
INFO [11-06|11:10:30] Successfully sealed new block            number=24 hash=383202…0d2002
INFO [11-06|11:10:30] 🔨 mined potential block                  number=24 hash=383202…0d2002
INFO [11-06|11:10:30] Commit new mining work                   number=25 txs=0 uncles=0 elapsed=379.078µs

true
```
node1运行结果：
```go
INFO [11-06|11:10:38] Imported new chain segment               blocks=4 txs=0 mgas=0.000 elapsed=1.844ms mgasps=0.000 number=24 hash=383202…0d2002 ignored=4
INFO [11-06|11:10:40] Read the next message from the remote peer in pm.handleMsg() 
INFO [11-06|11:10:40] handleMsg() ---NewBlockMsg----------- 
INFO [11-06|11:10:40] Read the next message from the remote peer in pm.handleMsg() 
INFO [11-06|11:10:40] handleMsg() ---NewBlockHashesMsg----------- 
INFO [11-06|11:10:40] Imported new chain segment               blocks=1 txs=0 mgas=0.000 elapsed=292.206µs mgasps=0.000 number=25 hash=c0e8f4…e9449d

```

* 解决方法
问题1解决后，该问题不存在。。。。。。。
