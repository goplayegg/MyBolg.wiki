### 账户模型
在Solana系统上，存在3种账户:

- 数据账户，用于存储数据；
- 程序账户，用于存储可执行程序；(程序帐户的地址被称为 program_id )
- 原生账户（Native accounts），它们代表着Solana系统中的诸多原生程序（用来维护系统运转、质押和投票等）

在数据账户中, 又分两份种类型:

- 系统拥有的账户
- PDA (Program Derived Address) 账户，也就是程序派生账户

每个帐户都有一个地址(通常是公钥)和一个所有者(程序帐户的地址)。

字段名 | 含义
| -------| -------- | 
lamports | 该账户所拥有的SOL原生代币数额（以lamports为单位）
owner | 该账户的程序owner(createAccount时候可以自己指定)
executable | 表明该账户是否可处理instructions
data | 该账户存储的原始字节数组（程序账户存代码，数据账户存数据，帐户的最大大小为10mB，程序派生地址账户(PDA accounts)的最大大小为 10kb）
rent_epoch | 存储费将要缴纳的epoch

### 所有权的规则:
- 只有数据帐户的owner才能修改其data和lamports
- 任何人都可以将lamports存入数据账户
- 如果帐户的数据为零，帐户的所有者可以为其分配一个新的所有者

程序帐户不存储状态。
例如，如果您有一个计数器程序，允许您递增计数器，则必须创建两个帐户，一个帐户用于存储程序代码，另一个帐户用于存储计数器。
你的数据账户的owner指向你的程序账户，后者的owner可能是系统账户
为了防止账户被删除，必须支付Rent租金（存储费）。

### 存储费（Rent）
在帐户上存储数据需要花费SOL维护，这笔费用由存储数据数据的账户支付存储费来获得。如果您的帐户中有相当于2年租金的最低余额，您的帐户将免交租金。您可以通过关闭帐户和发送lamports回您的钱包来收回这笔账户上的存款。

存储费在以下两个不同的情况下，进行结算或缴纳:
- 当该账户被一个交易引用了
- 一个epoch到了

由系统账户收取的存储费的一部分会被销毁，而剩下的部分会在每个槽的末尾分配给投票账户。
如果账户没有足够的钱支付存储费，账户将被释放，数据将被删除。

### 程序、数据分离
每个账户都指定了一个程序作为其所有者。任何账户的data可读，但只有该账户的Owner程序可改
程序处理来自最终用户和其他程序的指令(instructions)
所有程序都是**“无状态”**的: 它们交互的任何数据都存储在独立的帐户中，这些账户将通过指令(instructions)传给程序
程序本身存储在帐户中标记为： executable
指令里的参数总是包括:
- program_id: pubkey
- accounts: array,
- instruction_data: byte array

### 原生程序 & Solana程序库
Solana配备了许多程序，作为链上互动的核心构件。这些程序被分为原生程序和solana程序库(SPL)程序(简称SPL程序)。
原生程序提供了操作验证器所需的基本功能。在这些程序中，最著名的是System Program（系统程序），它负责管理新帐户和在账户之间转移SOL。
SPL程序支持许多链上活动，包括创建、交换和出借代币，以及生成股权质押池和维护链上命名服务。SPL代币Program可以直接通过CLI调用，而其他像关联代币帐户Program通常是由自定义程序组成的。

### 交易
- 指令是Solana里的最基本的操作单元
- 每个指令包含:
  - program_id 对应着程序
  - accounts 数组，里面存放着读出和写入的账户地址
  - instruction_data 字节数组，它具体与关联的程序定义并解析
- 多个指令可以打包到一笔交易中
- 每个交易包含:
  - accounts数组 ，里面存放着读出和写入的账户地址
  - 不少于一条的指令
  - 最近的 blockhash （用于防止重复和消除陈旧的交易）
  - 不少于一条的签名
- 按照顺序和原子的方式处理交易中的指令
- 如果指令的任何一部分失败，则整个交易失败。
- 交易被限制为不超过1232字节
- 从帐户借出钱或修改其数据的交易都需要帐户持有人(是holder，不是Onwer)的签名

### 费用
- 交易费，用于传播交易 (aka “gas fees”)
- 存储费，用于在链上存储数据

在撰写本文时，交易费用仅由所需签名的数量决定(即:’ lamports_per_signature ')，而不是根据所使用的资源数量。这是因为目前所有事务的硬上限为1232字节。
所有交易都需要至少一个“可写”帐户来签署交易。一旦提交，首先被序列化的可写签名者帐户将是交易费用支付人。无论交易成功或失败，该账户都将支付交易的费用。如果手续费支付人没有足够的余额支付交易费用，交易将被取消。
所有交易费用的50%由生成块的验证器获得，另50%被销毁。可以激励验证者处理尽可能多的交易。

### 程序派生地址 PDA
- 程序A派生出一个账户B，A能够为B签名，那么称B是派生自A的一个PDA
- 使用pda，程序可以通过编程方式对某些地址签名，而不需要私钥
- pda是看起来像公钥的32字节字符串，但没有相应的私钥
- find_program_address(seed, programId)得到一个PDA和bump(ed25519椭圆的凸起)
- 该程序可以create_program_address(bump, program_id)，来为其pda签名，invoke_signed调用cpi
- PDA只能由生成它的程序来签名
- 除了允许程序对不同的指令进行签名外，pda还为索引帐户提供类似hashmap的接口。

**PDA一般跟CPI（程序A调用程序B）配合使用。
程序可以被任何人调用，所以必须验证合法性，改一个数据账户，必须在交易中传它的签名
那么A调用B来改AccoutC，那么Account C必须是派生自A的PDA，A才能提供C的签名传给B去改C**

### 一些限制
* Stack容量 4K
* Runtime 200，000 compute unites
* CPI depth of 4
* Tx 1232 bytes 包括了输入到指令里的程序入参data

### 其他
交易格式
![solana交易格式](https://img-blog.csdnimg.cn/c25470725aa04f0fab1d130afc5267c6.png#pic_center)


SPL token

![SPL Token](https://img-blog.csdnimg.cn/4ad4475fc42e4f9db90a41a23d54d865.png#pic_center)

参考博客
[https://blog.csdn.net/DongAoTony/article/details/124548323](https://blog.csdn.net/DongAoTony/article/details/124548323)
