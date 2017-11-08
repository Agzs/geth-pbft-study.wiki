### 随记
随想随记

### 1、peer连通问题
两两互联，才能广播消息彼此消息，新加入的signer需要和其他所有signer互联，会不会太麻烦？在signer间共享各自连接的peer？

### 2、pbftID问题
不管什么用户，即使没有指定，也会默认为0？ 做两套系统？普通用户版的不存在seal和processEvent中的PBFT操作？

### 3、普通节点问题
普通节点加入到p2p中，就会接收signer广播的消息并进行响应，做两套系统？

### 4、交易问题
交易的产生者，必须和主节点两两互联，交易才能被处理，如果发生viewchange，主节点变了，连接也得变？ 和问题1类似

### 5、批量模拟
模拟庞大的用户群，每个都得addPeer()...

### 6、PBFT时间timeout设置
VP个数不同，共识成功的时间不同，控制VP个数，3 < n < X ?

### 7、viewchange测试（学姐负责）
哪些情形触发？ timeout设置? 

### 8、主节点分配编号问题
还未测试编号上限，可能会出错

### 9、安全问题
通过puppeth配置，生成.json文件，比如命名为pbft.json，然后通过`geth --datadir pbft/node2/data init pbft.json`初始化创世区块，该文件是可编辑的，可随便更改signer和余额。