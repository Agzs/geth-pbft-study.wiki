### 11.16 push

ethereum/go-ethereum/p2p/server.go
```go
//=> for self enode. --Agzs 11.16
var IsSelfNode *string

// listenLoop runs in its own goroutine and accepts
// inbound connections.
func (srv *Server) listenLoop() {
	defer srv.loopWG.Done()
	//=>log.Info("RLPx listener up", "self", srv.makeSelf(srv.listener, srv.ntab))
	//================> --Agzs 11.16
	node := srv.makeSelf(srv.listener, srv.ntab)
	str := node.String()
	IsSelfNode = &str
	log.Info("RLPx listener up", "self", node)
	//================> --Agzs
        ...
}
```