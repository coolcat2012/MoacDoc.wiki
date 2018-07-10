我们墨客的代码目前是私有的，主要三个文件：

这个是子链的协议合约，用来让SCS注册进来，交钱或者退款等逻辑都在这个合约里面。这个合约最终可以
维护一组交钱过的SCS，将来的子链合约会从这个合约里面选择候选人（比如100个SCS）
https://github.com/innowells/moac-vnode/blob/vnode-shanghai-l/solidity/SubChainProtocolBase.sol

这个合约是子链合约，用来控制子链的。每个子链一定有一个单独的这个合约。多个子链合约可以share一个
协议合约，也可以有自己单独的协议合约。子链合约可以生成一组SCS，可以注册Monitor和Backup节点，
可以处理Flush的逻辑，奖励和罚款的逻辑等等。
https://github.com/innowells/moac-vnode/blob/vnode-shanghai-l/solidity/SubChainBase.sol

这个合约目前用来注册和维护Proxy存储节点，并有挑选随机Proxy Vnode存储节点的函数。SCS会通过这个合约
来得到Proxy临时存储服务器，用来同步SCS节点之间区块数据
https://github.com/innowells/moac-vnode/blob/vnode-shanghai-l/solidity/VnodeProtocolBase.sol

### 第一步 编译sol代码，生成ABI和BIN （接口描述，二进制执行代码）

如何编译？可以用remix（https://remix.ethereum.org/），但如果只是在Vnode的console里面运行js文件部署合约，
我们可以简单的运行solcjs命令行：

```
cd $GOPATH/src/github.com/innowells/moac-vnode/solidity
solcjs -o abibin --optimize --abi --bin SubChainBase.sol SubChainProtocolBase.sol VnodeProtocolBase.sol

$ ls -l abibin/
total 184
-rw-r--r--  1 yuechaoma  staff    228 Jun 26 01:02 SubChainBase_sol_SCSRelay.abi
-rw-r--r--  1 yuechaoma  staff      0 Jun 26 01:02 SubChainBase_sol_SCSRelay.bin
-rw-r--r--  1 yuechaoma  staff  11505 Jun 26 01:02 SubChainBase_sol_SubChainBase.abi
-rw-r--r--  1 yuechaoma  staff  29556 Jun 26 01:02 SubChainBase_sol_SubChainBase.bin
-rw-r--r--  1 yuechaoma  staff   4935 Jun 26 01:02 SubChainProtocolBase_sol_SubChainProtocolBase.abi
-rw-r--r--  1 yuechaoma  staff  10784 Jun 26 01:02 SubChainProtocolBase_sol_SubChainProtocolBase.bin
-rw-r--r--  1 yuechaoma  staff    294 Jun 26 01:02 SubChainProtocolBase_sol_SysContract.abi
-rw-r--r--  1 yuechaoma  staff      0 Jun 26 01:02 SubChainProtocolBase_sol_SysContract.bin
-rw-r--r--  1 yuechaoma  staff    294 Jun 26 01:02 VnodeProtocolBase_sol_SysContract.abi
-rw-r--r--  1 yuechaoma  staff      0 Jun 26 01:02 VnodeProtocolBase_sol_SysContract.bin
-rw-r--r--  1 yuechaoma  staff   2293 Jun 26 01:02 VnodeProtocolBase_sol_VnodeProtocolBase.abi
-rw-r--r--  1 yuechaoma  staff   8588 Jun 26 01:02 VnodeProtocolBase_sol_VnodeProtocolBase.bin
```

> 注：怎么安装solcjs？
> 这个工具可以在以太坊的网址上下载安装：
> ```
> https://github.com/ethereum/solc-js
> ```
> 比如在苹果机安装可以运行
> ```
> npm install -g solc
> ```

### 第二步 更新javascript文件
```
deploy_p1.js 更新SubChainProtocolBase_sol_SubChainProtocolBase部分
deploy_s1.js 更新SubChainBase_sol_SubChainBase部分
deploy_v1.js 更新VnodeProtocolBase_sol_VnodeProtocolBase部分
```

### 第三步 部署安装这三个合同
打开vnode的一个console对话窗口，执行
```
 loadScript("deploy_p1.js")
 loadScript("deploy_s1.js")
 loadScript("deploy_v1.js")
```