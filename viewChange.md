待完善。。。

当主节点挂掉后就触发了viewchange协议。新的view要延续上一个view的最终状态，比如给此时收到的新请求编号，还有处理上一个view还没来得及完全处理号的请求。

> The basic idea behind the protocol is for the new primary to read information about stable and prepared certificates from a quorum and to propagate this information to the new view.
## viewChange
`viewchange`

```go
type ViewChange struct {
	View      uint64           `protobuf:"varint,1,opt,name=view" json:"view,omitempty"`
	H         uint64           `protobuf:"varint,2,opt,name=h" json:"h,omitempty"`
	Cset      []*ViewChange_C  `protobuf:"bytes,3,rep,name=cset" json:"cset,omitempty"`
	Pset      []*ViewChange_PQ `protobuf:"bytes,4,rep,name=pset" json:"pset,omitempty"`
	Qset      []*ViewChange_PQ `protobuf:"bytes,5,rep,name=qset" json:"qset,omitempty"`
	ReplicaId uint64           `protobuf:"varint,6,opt,name=replica_id,json=replicaId" json:"replica_id,omitempty"`
	Signature []byte           `protobuf:"bytes,7,opt,name=signature,proto3" json:"signature,omitempty"`
	Signer    common.Address   `protobuf:"bytes,8,opt,name=signer,proto3" json:"signature,omitempty"` //=> add Signer used for verifying signature --Agzs
}

type ViewChange_C struct {
	SequenceNumber uint64 `protobuf:"varint,1,opt,name=sequence_number,json=sequenceNumber" json:"sequence_number,omitempty"`
	Id             string `protobuf:"bytes,3,opt,name=id" json:"id,omitempty"`
}

type ViewChange_PQ struct {
	SequenceNumber uint64 `protobuf:"varint,1,opt,name=sequence_number,json=sequenceNumber" json:"sequence_number,omitempty"`
	BlockHash      string `protobuf:"bytes,2,opt,name=block_hash,json=blockHash" json:"block_hash,omitempty"`
	View           uint64 `protobuf:"varint,3,opt,name=view" json:"view,omitempty"`
}
```
* Pset 保存上一个view中达到prepared状态的请求的一些信息。该集合只在发生viewchange时生效。
Pset中的赋值发生在`calcPSet()`，借助`certStore`进行赋值
>a quorum certificate with the PRE-PREPARE and 2 f matching PREPARE messages for sequence number n, view v, and request m，如果一个replica达到了英文所说的条件，那么我们就说该请求在这个replica上的状态是prepared
* Qset 记录在上一个view里到达pre-prepared状态的请求的一些信息。该集合只在发生viewchange时生效。
Qset中的赋值发生在`calcQSet()`，借助`certStore`进行赋值
>如果一个replica对请求m发出了PRE-PREPARE和PREPARE信息，那么我们就说该请求m在这个replica节点上处于pre-prepared状态
* Cset 保存(sequence_number, checkpoint_digest)
* h 是指 replica_i所保存的最近稳定的checkpoint的sequence number，即代码中的low water mark。
* H 即代码中的high water mark，且H = h + L，L为log size。
* n 分配给消息的编号，h < n < H
>对某个replica来说，它的低水位h等于它上一个stable checkpoint的编号，高水位H=h+L，L是指定的log数值，它一般是checkpoint周期K的常数倍（这个常数是比较小的， 比如2倍），这样即使该replica步伐很快，它处理的请求编号达到高水位H后也得停一停自己的脚步，等待其他的replica, 直到它的stable checkpoint发生变化，它才能继续向前。

`viewchange`中PSet和QSet, 与pbftCore中的pset、qset关系密切：
```go
type pbftCore struct {
	...
	pset  map[uint64]*ViewChange_PQ //=> (ViewChange_PQ.SequenceNumber, ViewChange_PQ)
	qset  map[qidx]*ViewChange_PQ   //=> (qidx{ViewChange_PQ.BlockHash, ViewChange_PQ.SequenceNumber}, ViewChange_PQ)
        ...
}
type qidx struct {
	d string
	n uint64
}
```
### summary
当其他节点发现主节点为恶意节点时，他们让自己的`view ++`(实际上指定了primary_Node=view % R，R为replica的总数)，然后`sendViewChange()`向其他replica广播

其他replica收到viewChange事件后，启动`recvViewChange()`函数，当同一个replica收集到同一个view的viewchange数量达到(pbftCore.N - pbftCore.f)时，会发送一个`viewChangeQuorumEvent`事件

在`processEvent()`函数中对应`viewChangeQuorumEvent`事件的case分支下，如果当前的replica为新的view下的primary，则会调用`sendNewView()`，然后广播`NewView`，其他replica收到`NewView`后进行处理调用`processNewView()`；若为其他replica，则直接调用`processNewView()`处理；

在`processNewView()`中会对请求(也就是block)进行合法分配编号，然后在`processNewView2()`中为这些请求初始化`prePrepare`，最终返回`viewChangedEvent`事件。