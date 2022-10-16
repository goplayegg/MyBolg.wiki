常见的共识算法有很多，例如PoW（Proof of Work，工作量证明）、PoS（Proof of Stake，权益证明）、DPoS（Delegate Proof of Stake，委托权益证明）、PBFT（Practical Byzantine Fault Tolerance，实用拜占庭容错算法）等。

https://blog.csdn.net/Blockchain_lemon/article/details/84801413
共识算法的选择与应用场景高度相关，可信环境使用Paxos 或者RAFT，带许可的联盟可使用PBFT ，非许可链可以是PoW，PoS，Ripple共识等。根据根据自己的实际需求选择共识算法，才是最优解。

拜占庭将军问题。

拜占庭将军问题是Leslie Lamport在10世纪80年代提出的一个假想问题。拜占庭是东罗马帝国的首都，由于当时拜占庭罗马帝国国土辽阔，每支军队的驻地分隔很远，将军们只能靠信使传递消息。发生战争时将军们必须制订统一的行动计划。

零知识证明、IPFS 星际文件系统(InterPlanetary File System)

拜占庭容错共识算法
发生故障的节点被称为为拜占庭节点，而正常的节点为非拜占庭节点。