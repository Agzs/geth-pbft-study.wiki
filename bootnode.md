未完。。。

在server运行之前，需要进行配置，配置流程如下：
```go
geth(ctx) >> makeFullNode(ctx) >> makeConfigNode(ctx) >> utils.SetNodeConfig(ctx, &cfg.Node) >> SetP2PConfig(ctx, &cfg.Node.P2P)
```
p2p的配置调用`SetP2PConfig()`实现，该函数中牵扯一些`node discover`的初始配置，如下
```go
func SetP2PConfig(ctx *cli.Context, cfg *p2p.Config) {
	setNodeKey(ctx, cfg)
	setNAT(ctx, cfg)
	setListenAddress(ctx, cfg) // setListenAddress creates a TCP listening address string from set command line flags.
	setDiscoveryV5Address(ctx, cfg) // setDiscoveryV5Address creates a UDP listening address string from set command line flags for the V5 discovery protocol.
	setBootstrapNodes(ctx, cfg) // setBootstrapNodes creates a list of bootstrap nodes from the command line flags, reverting to pre-configured ones if none have been specified.
	setBootstrapNodesV5(ctx, cfg) // // setBootstrapNodesV5 creates a list of bootstrap nodes from the command line flags, reverting to pre-configured ones if none have been specified.

	...
	if ctx.GlobalIsSet(NoDiscoverFlag.Name) || ctx.GlobalBool(LightModeFlag.Name) {
		cfg.NoDiscovery = true
	}

	...
	if ctx.GlobalIsSet(DiscoveryV5Flag.Name) {
		cfg.DiscoveryV5 = ctx.GlobalBool(DiscoveryV5Flag.Name)
	} else if forceV5Discovery {
		cfg.DiscoveryV5 = true
	}

	...
}
```
`setBootstrapNodes()`中含有`BootstrapNodes`的操作，其中，`BootstrapNodes`存在默认值，保存在`go-ethereum/params/bootnodes.go`的`MainnetBootnodes`变量中。如下：
```go
func setBootstrapNodes(ctx *cli.Context, cfg *p2p.Config) {
	urls := params.MainnetBootnodes
	switch {
	case ctx.GlobalIsSet(BootnodesFlag.Name) || ctx.GlobalIsSet(BootnodesV4Flag.Name):
		if ctx.GlobalIsSet(BootnodesV4Flag.Name) {
			urls = strings.Split(ctx.GlobalString(BootnodesV4Flag.Name), ",")
		} else {
			urls = strings.Split(ctx.GlobalString(BootnodesFlag.Name), ",")
		}
	case ctx.GlobalBool(TestnetFlag.Name):
		urls = params.TestnetBootnodes
	case ctx.GlobalBool(RinkebyFlag.Name):
		urls = params.RinkebyBootnodes
	}

	cfg.BootstrapNodes = make([]*discover.Node, 0, len(urls))
	for _, url := range urls {
		node, err := discover.ParseNode(url)
		if err != nil {
			log.Error("Bootstrap URL invalid", "enode", url, "err", err)
			continue
		}
		cfg.BootstrapNodes = append(cfg.BootstrapNodes, node)
	}
}
```


后期在server.Start()函数中，使用`newDialState(srv.StaticNodes, srv.BootstrapNodes, srv.ntab, dynPeers, srv.NetRestrict)`初始化`dialstate`，作为其成员变量`bootnodes`，在`dialstate`的方法`newTasks()`中，有如下使用：
```go
        // If we don't have any peers whatsoever, try to dial a random bootnode. This
	// scenario is useful for the testnet (and private networks) where the discovery
	// table might be full of mostly bad peers, making it hard to find good ones.
	if len(peers) == 0 && len(s.bootnodes) > 0 && needDynDials > 0 && now.Sub(s.start) > fallbackInterval {
		bootnode := s.bootnodes[0]
		s.bootnodes = append(s.bootnodes[:0], s.bootnodes[1:]...)
		s.bootnodes = append(s.bootnodes, bootnode)

		if addDial(dynDialedConn, bootnode) {
			needDynDials--
		}
	}
```
其中`addDial`为`newTasks()`中的函数类型变量，具体函数如下如下：
```go
func(flag connFlag, n *discover.Node) bool {
	if err := s.checkDial(n, peers); err != nil {
		log.Trace("Skipping dial candidate", "id", n.ID, "addr", &net.TCPAddr{IP: n.IP, Port: int(n.TCP)}, "err", err)
		return false
	}
	s.dialing[n.ID] = flag
	newtasks = append(newtasks, &dialTask{flags: flag, dest: n})
	return true
}
```
该函数中，`peers`为`newTasks()`的参数，`s`为`dialstate`，`newtasks`为`newTasks()`的函数返回值。

===============================================================
### 配置之后，启动服务流程
```go
geth() >> startNode() >> StartNode() >> node.Start() >> server.Start() >> server.run() >> for, scheduleTasks()
 >> startTasks() >> go, t.Do(srv); >> dialTask.resolve(srv) >> srv.ntab.Resolve(t.dest.ID) >> Lookup(targetID)
 >> lookup(targetID, true) >> findnode()
```

===============================================================
### 实际操作

在终端1中运行 $ bootnode
提示：Fatal: Use -nodekey or -nodekeyhex to specify a private key

### 相关链接

[Connecting to the network](https://github.com/ethereum/go-ethereum/wiki/Connecting-to-the-network)

[Setting up private network or local cluster](https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster)

[Private network](https://github.com/ethereum/go-ethereum/wiki/Private-network)

[bootnodes.go](https://github.com/ethereum/go-ethereum/blob/master/params/bootnodes.go)
