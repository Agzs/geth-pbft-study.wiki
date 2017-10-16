## snapshot

### 结构体
```go
// Snapshot is the state of the authorization voting at a given point in time.
type Snapshot struct {
	config   *params.CliqueConfig // Consensus engine parameters to fine tune behavior
	sigcache *lru.ARCCache        // Cache of recent block signatures to speed up ecrecover

	Number  uint64                      `json:"number"`  // Block number where the snapshot was created
	Hash    common.Hash                 `json:"hash"`    // Block hash where the snapshot was created
	Signers map[common.Address]struct{} `json:"signers"` // Set of authorized signers at this moment
	Recents map[uint64]common.Address   `json:"recents"` // Set of recent signers for spam protections
	Votes   []*Vote                     `json:"votes"`   // List of votes cast in chronological order
	Tally   map[common.Address]Tally    `json:"tally"`   // Current vote tally to avoid recalculating
}
```

注意到：

1）`sigcache`为`*lru.ARCCache`类型，为缓存算法LRU(Least recently used,最近最少使用)，该变量和`Clique`中的`signatures`变量相关联，主要用于从`signature`中恢复`signer`。

2） `Number`在创建`snapshot`时保存了当时的区块号，实际上`Number`保存了从`gensis`开始计数到目前为止，`snapshot`共处理的`header`个数，注意，这里的`header`不包括重复的`header`，并且该`header`的`Number`是连续的。

3）`Hash`保存与`Number`相对的`header`的`hash`

4) `Signer`只保存当前状态下授权者，为字典类型，`key`为`Signer`的地址，`value`为空结构体。

5) `Recent`保存当前已签过名的`Signer`，数目始终维持在`header.number-(len(snap.Signers)/2 + 1)`

6) `Votes`保存最近未签过名的`Signer`的`vote`

7) `Tally`保存投票数过半的`Tally`，票数保存在`Tally.Votes`中。

### 主要函数

1）func newSnapshot(config *params.CliqueConfig, sigcache *lru.ARCCache, number uint64, hash common.Hash, signers []common.Address) *Snapshot

初始化函数，根据传递的参数将`Snapshot`初始化，值得注意的是`Signers`成员变量在此函数中以`(signer_address, struct{})`形式完全初始化，在`Clique`的`snapshot()`方法中被调用，且仅此一处。

2) func loadSnapshot(config *params.CliqueConfig, sigcache *lru.ARCCache, db ethdb.Database, hash common.Hash) (*Snapshot, error)

从数据库中加载已存在的`snapshot`，由于每1024个块保存一次`snapshot`，所以调用该函数，可直接使用前期已保存的`snapshot`，与该函数相对应的是`func (s *Snapshot) store(db ethdb.Database) error`，该函数用于存储，每1024个块保存一次`snapshot`（第0块也需保存一次），供`loadSnapshot()`加载。

3) cast() 和 uncast()

`cast(address common.Address, authorize bool)`向`snapshot.Tally`中添加新的投票，若`address`存在，则票数加1; 若`address`不存在，创建新的投票。主要用于授权新的`signer`。

`uncast(address common.Address, authorize bool)`与`cast()`执行相反操作

这两个函数执行后，都需要更改`snap.Votes`，或添加，或删除。

4) apply(headers []*types.Header)

该函数为核心函数，根据不同情况处理参数`header`，最终返回一个新的`snap`，该函数在`Clique`的`snapshot()`方法中被调用，且仅此一处。

该函数通过`for`循环依照每个`header`处理`snap`，先后修改`snap.Recents`、`snap.Signers`、`snap.Votes`、`snap.Tally`，for循环结束后，修改`snap.Number += uint64(len(headers))`和`snap.Hash = headers[len(headers)-1].Hash()`

5) signers() []common.Address

该函数实际为选择排序算法，用于对当前状态下的`Signers`进行排序，每`Clique.config.Epoch+1`个块时被调用，将当前状态下所有的`Signers`保存到第`Clique.config.Epoch`号块的`header.Extra`中。`Clique`中默认`Epoch`为30000。

6) func (c *Clique) snapshot(chain consensus.ChainReader, number uint64, hash common.Hash, parents []*types.Header) (*Snapshot, error)

`Clique`的方法，主要在Prepare()、verifyCascadingFields()、verifySeal()、Seal()中被调用。通过传递的参数，主要根据`number`和`headers`的多种情况返回`snap`。值得注意的是，该函数的被调用时：`snapshot(chain, number-1, header.ParentHash, parents)`，所传递的`number`为当前`header.Number-1`,处理的`headers`也是当前`header`的祖先。

### 个人理解
`Snapshot`始终伴随着`Blockchain`，`Snapshot`以`(snap.hash, snap)`的形式保存在`Clique.recents`中。举个例子，比如，当前块号为16，需要获取snap中保存的数据(比如Signers、Recents等)，但是Clique.recents只保存了snap1(0-8)，然后snapshot()就会从15号块向前查找snap，直到找到第8号块，然后再顺序处理9-15号块，形成新的snap2(0-15)，采用此种机制，0-8号块之前已处理过了，并且已保存起来，后期直接使用，无需重复此过程，以此类推，每1024个块保存一次`snapshot`。
