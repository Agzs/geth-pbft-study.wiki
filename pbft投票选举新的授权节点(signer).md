
在`console`界面执行`pbft.Propose("0x....", true)`，实际调用`consensus/pbft`目录下的`api.go`中的`Propose()`函数，该函数如下：
```go
func (api *API) Propose(address common.Address, auth bool) {
	api.pbft.lock.Lock()
	defer api.pbft.lock.Unlock()

	api.pbft.proposals[address] = auth
}

```
该函数将在`pbft`的`proposals`成员变量中添加新的元素`(address, auth)`，该变量主要在`pbft.go`中的`Prepare()`函数中使用
```go
func (c *PBFT) Prepare(chain consensus.ChainReader, header *types.Header) error {
	// If the block isn't a checkpoint, cast a random vote (good enough for now)
	header.Coinbase = common.Address{}
	header.Nonce = types.BlockNonce{}

	number := header.Number.Uint64()

	// Assemble the voting snapshot to check which votes make sense
	snap, err := c.snapshot(chain, number-1, header.ParentHash, nil)
	...

	if number%c.config.Epoch != 0 {
		c.lock.RLock()

		// Gather all the proposals that make sense voting on
		addresses := make([]common.Address, 0, len(c.proposals))
		for address, authorize := range c.proposals {
			if snap.validVote(address, authorize) {
				addresses = append(addresses, address)
			}
		}
		// If there's pending proposals, cast a vote on them
		if len(addresses) > 0 {
			header.Coinbase = addresses[rand.Intn(len(addresses))]
			if c.proposals[header.Coinbase] {
				copy(header.Nonce[:], nonceAuthVote)
			} else {
				copy(header.Nonce[:], nonceDropVote)
			}
		}
                c.lock.RUnlock()
	}
        ...
}
```
`Prepare()`函数会对`proposals`进行处理，如果`proposals`不为空，便将`proposals`的信息添加到`addresses`切片中，然后随机从下标`[0,n)`中选取一个数，将其对应的元素值保存到`header.Coinbase`，然后后期只对`header.coinbase`进行处理。另外，将授权与撤销的标识通过`header.Nonce[:]`进行表示。该函数在`func (self *worker) commitNewWork()`中被调用。

后期，会通过调用`func (c *PBFT) snapshot(chain consensus.ChainReader, number uint64, hash common.Hash, parents []*types.Header) (*Snapshot, error)`函数间接调用
`func (s *Snapshot) apply(headers []*types.Header) (*Snapshot, error)`，在`apply()`函数中对`header.Coinbase`进行处理:
```go
func (s *Snapshot) apply(headers []*types.Header) (*Snapshot, error) {
          ...
          for _, header := range headers {
		...

		// Tally up the new vote from the signer
		var authorize bool
		switch {
		case bytes.Compare(header.Nonce[:], nonceAuthVote) == 0:
			authorize = true
		case bytes.Compare(header.Nonce[:], nonceDropVote) == 0:
			authorize = false
		default:
			return nil, errInvalidVote
		}
		if snap.cast(header.Coinbase, authorize) {
			snap.Votes = append(snap.Votes, &Vote{
				Signer:    signer,
				Block:     number,
				Address:   header.Coinbase,
				Authorize: authorize,
			})
		}
		// If the vote passed, update the list of signers
		if tally := snap.Tally[header.Coinbase]; tally.Votes > len(snap.Signers)/2 {
			if tally.Authorize {
				snap.Signers[header.Coinbase] = struct{}{}
			} else {
				...
			}
			...
                }
	    }
}
```
从该函数可以看出，该函数通过调用`cast()`函数为`head.coinbase`投票
```go
// cast adds a new vote into the tally.
func (s *Snapshot) cast(address common.Address, authorize bool) bool {
	// Ensure the vote is meaningful
	if !s.validVote(address, authorize) {
		return false
	}
	// Cast the vote into an existing or new tally
	if old, ok := s.Tally[address]; ok {
		old.Votes++
		s.Tally[address] = old
	} else {
		s.Tally[address] = Tally{Authorize: authorize, Votes: 1}
	}
	return true
}
```
`cast()`函数会对`head.coinbase`进行验证，并为其投上一票，最终返回`true`给`apply()`函数，并在`apply()`函数中将投票信息保存到`snap.Votes`中，此后验证投票是否超过当前所有`signers`总数的一半，若超过一半，则该`address`成为新的`signer`(授权节点)，可参与挖矿。

需要注意的是，由于投票是当前有效的`signers`每人一票才能作数，所以：

如果在`clique`中的话，由于每个`signer`轮流挖块，所以至少需要新挖出`len(signers)/2`个区块，就能使被投票的`address`成为正式的`signer`(授权节点)；

如果在pbft中，该机制显然不行，因为只有每次发生`viewchange`时，才会切换主节点，然后新的主节点才能投上一票，因此至少需要发生`len(signers)/2`次`viewchange`，才能使被投票的`address`成为正式的`signer`(授权节点)，这显然不现实，该机制需要进一步修改。。。

