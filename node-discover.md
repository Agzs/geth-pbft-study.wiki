### node discover
本文在[addPeer操作解析](https://github.com/Agzs/geth-pbft-study/wiki/addPeer%E6%93%8D%E4%BD%9C%E8%A7%A3%E6%9E%90)的基础上进行分析说明
```go
server.run() >> for, scheduleTasks() >> startTasks() >> go, t.Do(srv); >> dialTask.resolve(srv) >> srv.ntab.Resolve(t.dest.ID) >> Lookup(targetID) >> lookup(targetID, true)
```
通过不断调用，最终会在`lookup()`中调用`findnode()`函数
> findnode sends a findnode request to the given node and waits until the node has sent up to k neighbors.
```go
func (t *udp) findnode(toid NodeID, toaddr *net.UDPAddr, target NodeID) ([]*Node, error) {
	nodes := make([]*Node, 0, bucketSize)
	nreceived := 0
	errc := t.pending(toid, neighborsPacket, func(r interface{}) bool {
		reply := r.(*neighbors)
		for _, rn := range reply.Nodes {
			nreceived++
			n, err := t.nodeFromRPC(toaddr, rn)
			if err != nil {
				log.Trace("Invalid neighbor node received", "ip", rn.IP, "addr", toaddr, "err", err)
				continue
			}
			nodes = append(nodes, n)
		}
		return nreceived >= bucketSize
	})
	t.send(toaddr, findnodePacket, &findnode{
		Target:     target,
		Expiration: uint64(time.Now().Add(expiration).Unix()),
	})
	err := <-errc
	return nodes, err
}

```
该函数向指定的`toaddr`发送带有`findnodePacket`标识的`findnode`消息，`findnode`结构体如下：
```go
// findnode is a query for nodes close to the given target.
	type findnode struct {
		Target     NodeID // doesn't need to be an actual public key
		Expiration uint64
		// Ignore additional fields (for forward compatibility).
		Rest []rlp.RawValue `rlp:"tail"`
	}
```
`findnode()`函数仅在`p2p/discover/table.go`中的`lookup(targetID NodeID, refreshIfEmpty bool)`中被调用，而`lookup()`函数在两处函数中被调用：

1)`func (tab *Table) Lookup(targetID NodeID) []*Node` 
> Lookup performs a network search for nodes close to the given target. It approaches the target by querying nodes that are closer to it on each iteration. 
> The given target does not need to be an actual node identifier.

2)`func (tab *Table) doRefresh(done chan struct{})`
> doRefresh performs a lookup for a random target to keep buckets full. seed nodes are inserted if the table is empty (initial bootstrap or discarded faulty peers).

两处调用是存在差别的，(1)中通过`tab.lookup(targetID, true)`调用，其中`targetID`为已知存在的ID，而(2)中通过`tab.lookup(target, false)`调用，其中的`target`为随机生成的，不确定是否存在；此外，bool类型的参数值用于区别是否是`refresh`操作。

而`findnodePacket`标识的`findnode`消息的处理类似`pbftMessage`的处理，首先在启动服务器时，启动了一系列服务，通过层层调用，最终会通过`goroutine`启动`readLoop()`函数，该函数通过for死循环处理收到的新消息，如下：
```go
ListenUDP() >> newUDP() >> go udp.readLoop() >> for, t.handlePacket(from, buf[:nbytes])
```

```go
func (t *udp) readLoop() {
	defer t.conn.Close()
	// Discovery packets are defined to be no larger than 1280 bytes.
	// Packets larger than this size will be cut at the end and treated as invalid because their hash won't match.
	buf := make([]byte, 1280)
	for {
		nbytes, from, err := t.conn.ReadFromUDP(buf)
		if netutil.IsTemporaryError(err) {
			// Ignore temporary read errors.
			log.Debug("Temporary UDP read error", "err", err)
			continue
		} else if err != nil {
			// Shut down the loop for permament errors.
			log.Debug("UDP read error", "err", err)
			return
		}
		t.handlePacket(from, buf[:nbytes])
	}
}
```
从函数中可以看到，`readLoop()`函数读出消息后，调用`handlePacket()`进行处理，如下：
```go
func (t *udp) handlePacket(from *net.UDPAddr, buf []byte) error {
	packet, fromID, hash, err := decodePacket(buf)
	if err != nil {
		log.Debug("Bad discv4 packet", "addr", from, "err", err)
		return err
	}
	err = packet.handle(t, from, fromID, hash)
	log.Trace("<< "+packet.name(), "addr", from, "err", err)
	return err
}
```
`handlePacket()`函数通过调用`decodePacket()`对收到的消息进行解码，分类别可解码出`ping`、`pong`、`findnode`、`neighbors`四种类型。
```go
func decodePacket(buf []byte) (packet, NodeID, []byte, error) {
	...
	var req packet
	switch ptype := sigdata[0]; ptype {
	case pingPacket:
		req = new(ping)
	case pongPacket:
		req = new(pong)
	case findnodePacket:
		req = new(findnode)
	case neighborsPacket:
		req = new(neighbors)
	default:
		return nil, fromID, hash, fmt.Errorf("unknown type: %d", ptype)
	}
	s := rlp.NewStream(bytes.NewReader(sigdata[1:]), 0)
	err = s.Decode(req)
	return req, fromID, hash, err
}
```
随后，在`handlePacket()`中，执行`packet.handle(t, from, fromID, hash)`，而packet为一个接口，该接口被
`ping`、`pong`、`findnode`、`neighbors`分别实现，所以若`packet`为`findnode`类型，则调用`findnode`的`handle()`方法，如下：
```go
func (req *findnode) handle(t *udp, from *net.UDPAddr, fromID NodeID, mac []byte) error {
	if expired(req.Expiration) {
		return errExpired
	}
	if t.db.node(fromID) == nil {
		// No bond exists, we don't process the packet. 
		return errUnknownNode
	}
	target := crypto.Keccak256Hash(req.Target[:])
	t.mutex.Lock()
	closest := t.closest(target, bucketSize).entries
	t.mutex.Unlock()

	p := neighbors{Expiration: uint64(time.Now().Add(expiration).Unix())}
	// Send neighbors in chunks with at most maxNeighbors per packet
	// to stay below the 1280 byte limit.
	for i, n := range closest {
		if netutil.CheckRelayIP(from.IP, n.IP) != nil {
			continue
		}
		p.Nodes = append(p.Nodes, nodeToRPC(n))
		if len(p.Nodes) == maxNeighbors || i == len(closest)-1 {
			t.send(from, neighborsPacket, &p)
			p.Nodes = p.Nodes[:0]
		}
	}
	return nil
}
```
从函数可以看出，通过调用`closest(target, bucketSize)`获得指定`target`相近（逻辑上距离相近）的Node数组closest，然后遍历该数组，并将每个合法的node转化为RpcNode，添加到neighbors的成员变量Nodes中，当达到一定条件后，会执行`t.send(from, neighborsPacket, &p)`，发送`neighborsPacket`标识的`neighbors`消息。

`neighbors`消息的接收和处理和`findnode`消息的过程相同，不同的是`handle()`方法：
```go
func (req *neighbors) handle(t *udp, from *net.UDPAddr, fromID NodeID, mac []byte) error {
	if expired(req.Expiration) {
		return errExpired
	}
	if !t.handleReply(fromID, neighborsPacket, req) {
		return errUnsolicitedReply
	}
	return nil
}

func (t *udp) handleReply(from NodeID, ptype byte, req packet) bool {
	matched := make(chan bool, 1)
	select {
	case t.gotreply <- reply{from, ptype, req, matched}:
		// loop will handle it
		return <-matched
	case <-t.closing:
		return false
	}
}
```
`neighbors`的`handle()`方法间接调用`handleReply()`方法，真正的消息处理也在该方法中，如上，从函数中可以看出，该函数会将`reply{from, ptype, req, matched}`发送到`t.gotreply`通道中；该通道中数据的读取在`loop()`中，`loop()`函数和`readLoop()`函数一样，都是在启动服务器，初始化UDP时，通过goroutine启动的函数，如下：
```go
func (t *udp) loop() {
      ...
      for {
	 resetTimeout()

	 select {
             ...
	     case r := <-t.gotreply:
		var matched bool
		for el := plist.Front(); el != nil; el = el.Next() {
			p := el.Value.(*pending)
			if p.from == r.from && p.ptype == r.ptype {
				matched = true
				// Remove the matcher if its callback indicates that all replies have been received. 
				// This isrequired for packet types that expect multiple reply packets.
				if p.callback(r.data) {
					p.errc <- nil
					plist.Remove(el)
				}
				// Reset the continuous timeout counter (time drift detection)
				contTimeouts = 0
			}
		}
		r.matched <- matched
               ...
          }
          ...
      }
      ...
}
    
```
该case分支中，plist相当于一个队列，依次从队首遍历到队尾，每个元素为`pending`类型，这些元素在`findnode()`函数中通过执行`t.pending(toid, neighborsPacket, func(r interface{}) bool {})`操作，将`&pending{from: id, ptype: ptype, callback: callback, errc: ch}`发送到`udp.addpending`通道中，然后在`loop()`函数中的`case p := <-t.addpending`分支，将数据添加到plist中。（注：`pending()`还被`pingPacket`和`pongPacket`调用，在此仅以`neighborsPacket`为例，因其callback函数复杂）

所以，执行`p.callback(r.data)`，实际上执行`findnode()`函数中t.pending()参数中自定义构造的函数，如下。而`r.data`实际为`handleReply()`的req参数，实际上为`neighbors`，最终将`neighbors`中的`Nodes`添加到`findnode()`函数的返回值`nodes`数组中。
```go
func(r interface{}) bool {
	reply := r.(*neighbors)
	for _, rn := range reply.Nodes {
		nreceived++
		n, err := t.nodeFromRPC(toaddr, rn)
		if err != nil {
			log.Trace("Invalid neighbor node received", "ip", rn.IP, "addr", toaddr, "err", err)
			continue
		}
		nodes = append(nodes, n)
	}
	return nreceived >= bucketSize
}
```

再从最开始`lookup()`中调用findnode()函数处说起，`lookup()`相关函数如下：
```go
func (tab *Table) lookup(targetID NodeID, refreshIfEmpty bool) []*Node {
	...
    for {
	// ask the alpha closest nodes that we haven't asked yet
	for i := 0; i < len(result.entries) && pendingQueries < alpha; i++ {
	    n := result.entries[i]
	    if !asked[n.ID] {
		asked[n.ID] = true
		pendingQueries++
		go func() {
			// Find potential neighbors to bond with
			r, err := tab.net.findnode(n.ID, n.addr(), targetID)
			if err != nil {
				// Bump the failure counter to detect and evacuate non-bonded entries
				fails := tab.db.findFails(n.ID) + 1
				tab.db.updateFindFails(n.ID, fails)
				log.Trace("Bumping findnode failure counter", "id", n.ID, "failcount", fails)

				if fails >= maxFindnodeFailures {
					log.Trace("Too many findnode failures, dropping", "id", n.ID, "failcount", fails)
					tab.delete(n)
				}
			}
			reply <- tab.bondall(r)
		}()
	    }
	}
	if pendingQueries == 0 {
		// we have asked all closest nodes, stop the search
		break
	}
	// wait for the next reply
	for _, n := range <-reply {
		if n != nil && !seen[n.ID] {
			seen[n.ID] = true
			result.push(n, bucketSize)
		}
	}
	pendingQueries--
    }
    return result.entries
}
```
`lookup()`函数在for循环中会启动goroutine，调用自定义的函数，先执行findnode()操作，后执行tab.bondall()操作，后续调用过程如下
```go
table.bondall() >> table.bond() >> table.pingpong() 和 table.add() >> table.ping() >> tab.net.ping(id, addr) <==> udp.ping()
```
最终在`udp.ping()`函数中发送带有`pingPacket`标识的`ping`消息，发送消息前，依然是通过`t.pending(toid, pongPacket, func(interface{}) bool { return true })`构造`pending`，然后将其发送`t.addpending`通道中，后续操作同`neighborsPacket`的`pending`
```go
func (t *udp) ping(toid NodeID, toaddr *net.UDPAddr) error {
	// TODO: maybe check for ReplyTo field in callback to measure RTT
	errc := t.pending(toid, pongPacket, func(interface{}) bool { return true })
	t.send(toaddr, pingPacket, &ping{
		Version:    Version,
		From:       t.ourEndpoint,
		To:         makeEndpoint(toaddr, 0), // TODO: maybe use known TCP port from DB
		Expiration: uint64(time.Now().Add(expiration).Unix()),
	})
	return <-errc
}
```
后期ping消息的读取和处理都和findnode相同，handle方法如下：
```go
func (req *ping) handle(t *udp, from *net.UDPAddr, fromID NodeID, mac []byte) error {
	if expired(req.Expiration) {
		return errExpired
	}
	t.send(from, pongPacket, &pong{
		To:         makeEndpoint(from, req.From.TCP),
		ReplyTok:   mac,
		Expiration: uint64(time.Now().Add(expiration).Unix()),
	})
	if !t.handleReply(fromID, pingPacket, req) {
		// Note: we're ignoring the provided IP address right now
		go t.bond(true, fromID, from, req.From.TCP)
	}
	return nil
}
```
在处理ping消息的时候，发送带有`pongPacket`标识的`pong`消息进行响应，后续`pong`消息的收发不再赘述。


### summary

该协议中共有四种类型的消息：ping、pong、findnode、neighbors，对应的标识分别为pingPacket、pongPacket、findnodePacket、neighborsPacket

当前node调用findnode()函数，通过给定target搜索该目标附近的node，并向其发送findnode消息；

对方收到findNode消息后，通过处理，以neighbors消息进行响应；

当前node收到neighbors消息，会处理其包含的nodes，并对这些nodes发送ping消息；

其他nodes会以pong消息进行响应.


### 其他相关资料

[RLPx Node Discovery Protocol](https://github.com/ethereum/go-ethereum/wiki/RLPx-----Node-Discovery-Protocol)

[以太坊P2P模块节点发现算法剖析](http://blog.csdn.net/weixin_40401264/article/details/78097842)

[Rlpx](https://github.com/ethereum/devp2p/blob/master/rlpx.md)