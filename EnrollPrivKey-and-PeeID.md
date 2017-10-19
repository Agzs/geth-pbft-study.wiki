
## EnrollPrivKey and PeeID

```go
type Impl struct {
	handlerFactory HandlerFactory
	handlerMap     *handlerMap
	ledgerWrapper  *ledgerWrapper
	secHelper      crypto.Peer
	engine         Engine
	isValidator    bool
	reconnectOnce  sync.Once
	discHelper     discovery.Discovery
	discPersist    bool
}
```
* peer.handlerMap = &handlerMap{m: make(map[pb.PeerID]MessageHandler)}
* peer.engine, err = engFactory(peer) = helper.GetEngine(peer) 返回engine
    * engine.helper = NewHelper(peer)
    * engine.consenter = controller.NewConsenter(engine.helper)>>pbft.GetPlugin(helper)>>New(helper)>>
	   newObcBatch(id, config, stack) >> newPbftCore(id, config, op, etf)

* peer.handlerFactory = peer.engine.GetHandlerFactory()
* peer.isValidator = ValidatorEnabled()
* peer.secHelper = secHelperFunc()  返回secHelper

**peer.engine.consenter.pbft**,peer为Impl类型

peer.handlerFactory实际上等于NewConsensusHandler()用于获得handler
ConsensusHandler.MessageHandler.Coordinator由Impl实现

**peer.secHelper.nodeImpl.enrollPrivKey**, secHelper为crypto.Peer类型，实际为crypto.peerImpl被强制转换

```go
type EngineImpl struct {
	consenter    consensus.Consenter
	helper       *Helper
	peerEndpoint *pb.PeerEndpoint
	consensusFan *util.MessageFan
}
```
**EngineImpl.peerEndpoint.peerID**
**peer.engine.peerEndpoint.peerID**

### summary

* **peer.engine.consenter.pbft**
* **peer.engine.peerEndpoint.peerID**
* **peer.secHelper.nodeImpl.enrollPrivKey**
* 都保存在peer中，peer为Impl类型
