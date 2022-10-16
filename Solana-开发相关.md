### 常用命令
* solana config set --url localhost \ devnet
* cargo build-bpf 构建链上程序的 BPF 字节码 sbf
* solana-test-validator 失败了
* solana program deploy target/deploy/helloworld.so 程序部署成功会返回 Program Id
* npm install安装依赖软件包 npm run start
* solana logs

### 错误处理
* solana program deploy ConnectionError(Url(UnableToConnect("wss://api.devnet.solana.com/")))
```
用Proxifier代理socks
https://www.cnblogs.com/nul1/p/13952992.html
```

* cargo-build-sbf 报错找不到home环境变量
```
将VSCode控制台改为Git Bash
```