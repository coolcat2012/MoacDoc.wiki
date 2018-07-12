前提条件：已经在本地建了一个私有链
已经启动了vnode，已经启动两个scs
在vnode上已经有了主账户，并已经启动挖矿，并且主账户已经有很多moac

安装nodejs的库：
```
npm install chain3 -g
npm install solc -g
```

启动vnode的时候打开rpcapi,否则有些api不能调用：
```
./moac --datadir ./data --networkid 102 --port 30303 --rpc --rpcport 8545 --verbosity 4 --nodiscover --rpcapi="db,mc,net,chain3,personal,debug"
```

运行nodejs
```
# node deploy.js
```

这是deploy.js的代码
```
const Chain3 = require('chain3');
const fs = require('fs');
const solc = require('solc');

const vnodeUri = 'http://localhost:8545';
var address = '';

let chain3 = new Chain3();
chain3.setProvider(new chain3.providers.HttpProvider(vnodeUri));

if(!chain3.isConnected()){
    throw new Error('unable to connect to moac vnode at ' + vnodeUri);
}else{
    console.log('connected to moac vnode at ' + vnodeUri);
    let coinbase = chain3.mc.coinbase;
    console.log('coinbase:' + coinbase);
    let balance = chain3.mc.getBalance(coinbase);
    console.log('balance:' + balance/1000000000000000000 + " MC");
    let accounts = chain3.mc.accounts;
    console.log(accounts);
    
    address = coinbase;
    if (chain3.personal.unlockAccount(address, '123456')) {
        console.log(`${address} is unlocaked`);
    }else{
        console.log(`unlock failed, ${address}`);
        throw new Error('unlock failed ' + address);
    }
}

//==========================================================================
//==========================================================================
console.log("Deploying the subchainprotocolbaseContract");

var basepath = "/Users/yuechaoma/go/src/github.com/innowells/moac-vnode/solidity/abibin424";
var abipath = basepath + "/SubChainProtocolBase_sol_SubChainProtocolBase.abi";
var binpath = basepath + "/SubChainProtocolBase_sol_SubChainProtocolBase.bin";
var abi = fs.readFileSync(abipath, "utf8");
var bin = fs.readFileSync(binpath, "utf8");
//console.log("abi:"+abi);
//console.log("bin:"+bin);
var protocol = "POR";
var bmin = 10;
var subchainprotocolbaseContract = chain3.mc.contract(JSON.parse(abi));
var subchainprotocolbase = subchainprotocolbaseContract.new(
   protocol,
   bmin,
   {
     from: chain3.mc.accounts[0], 
     data: '0x' + bin, 
     gas: '4700000'
   }
 );

console.log("subchainprotocolbaseContract is being deployed transaction: " + subchainprotocolbase.transactionHash);
waitBlock(subchainprotocolbase.transactionHash);

//==========================================================================
//==========================================================================
console.log("Deploying the vnodeprotocolbaseContract");

abipath = basepath + "/VnodeProtocolBase_sol_VnodeProtocolBase.abi";
binpath = basepath + "/VnodeProtocolBase_sol_VnodeProtocolBase.bin";
abi = fs.readFileSync(abipath, "utf8");
bin = fs.readFileSync(binpath, "utf8");

var bmin = 1;
var vnodeprotocolbaseContract = chain3.mc.contract(JSON.parse(abi));
var vnodeprotocolbase = vnodeprotocolbaseContract.new(
   bmin,
   {
     from: chain3.mc.accounts[0], 
     data: '0x' + bin,
     gas: '4700000'
   }
 );

console.log("vnodeprotocolbaseContract is being deployed transaction: " + vnodeprotocolbase.transactionHash);
waitBlock(vnodeprotocolbase.transactionHash);

//==========================================================================
//==========================================================================
console.log("Deploying the subchainbaseContract");

abipath = basepath + "/SubChainBase_sol_SubChainBase.abi";
binpath = basepath + "/SubChainBase_sol_SubChainBase.bin";
abi = fs.readFileSync(abipath, "utf8");
bin = fs.readFileSync(binpath, "utf8");

var proto = subchainprotocolbase.address ;
var vnodeProtocolBaseAddr = vnodeprotocolbase.address ;
var min = 1 ;
var max = 10 ;
var thousandth = 1 ;
var flushRound = 20 ;
var subchainbaseContract = chain3.mc.contract(JSON.parse(abi));
var subchainbase = subchainbaseContract.new(
   proto,
   vnodeProtocolBaseAddr,
   min,
   max,
   thousandth,
   flushRound,
   {
     from: chain3.mc.accounts[0], 
     data: '0x' + bin,
     gas: '9000000'
   }
 );

console.log("subchainbaseContract is being deployed transaction: " + subchainbase.transactionHash);
waitBlock(subchainbase.transactionHash);

//==========================================================================
//==========================================================================
console.log("send mc to scs and scs2");
scs1="0xcfFf88aF063D8783fCa45e19935EA1D3a3fEceF5";
sendtx(chain3.mc.accounts[0], scs1, 20);
waitBalance(scs1, 20);

scs2="0x4D591aE30e96F4A0487027cDfF98187280620111";
sendtx(chain3.mc.accounts[0], scs2, 20);
waitBalance(scs2, 20);

addfundtosubchain(subchainbase.address);
waitBalance(subchainbase.address, 10);

//==========================================================================
//==========================================================================
console.log("Registering SCS to the pool");

registertopool(subchainbase.address, scs1);
registertopool(subchainbase.address, scs2);

while (true) {
    let count = subchainprotocolbase.scsCount();
    if (count >= target) {
      console.log("registertopool has enough scs " + count);
      break;
    }
    console.log("Waiting registertopool, current scs count=" + count);
    sleep(5000);
}

let scslist=subchainprotocolbase.scsList(scs2);
console.log(scslist);

let startnum = chain3.mc.blockNumber;
while (true) {
    let number = chain3.mc.blockNumber;
    if (number > startnum + 5) {
      console.log("registertopool has enough scs " + number);
      break;
    }
    console.log("Waiting registertopool, current scs count=" + count);
    sleep(5000);
}

console.log("all Done!!!");
sleep(100000);

function registertopool(contractadd, scsaddress) {
    var registerdata = "0x4420e486000000000000000000000000"+address.substring(2);
    sendtx(chain3.mc.coinbase, contractadd, 12, registerdata);
}

function registeropen(contractadd) {
    sendtx(chain3.mc.coinbase, contractadd, 0, "0x5defc56c");
}

function addfundtosubchain(contractadd) {
    sendtx(chain3.mc.coinbase, contractadd, 10, "0xa2f09dfa");
}

function registerclose(contractadd) {
    sendtx(chain3.mc.coinbase, contractadd, 0, "0x69f3576f");
}

function subchainRegisterAsMonitor(contractadd, scsAddr)
{
	sendtx(chain3.mc.coinbase, contractadd, '0', '0x4e592e2f000000000000000000000000' + scsAddr );
}

function waitBlock(transactionHash) {
  while (true) {
    let receipt = chain3.mc.getTransactionReceipt(transactionHash);
    if (receipt && receipt.contractAddress) {
      console.log("contract has been deployed at " + receipt.contractAddress);
      break;
    }
    console.log("Waiting a mined block to include your contract... currently in block " + chain3.mc.blockNumber);
    sleep(5000);
  }
}

function waitBalance(addr, target) {
    while (true) {
        let balance = chain3.mc.getBalance(addr)/1000000000000000000;
        if (balance > target) {
          console.log("account has enough balance " + balance);
          break;
        }
        console.log("Waiting the account has enough balance " + balance);
        sleep(5000);
    }
  }

function sendtx(src, tgtaddr, amount, strData) {

	chain3.mc.sendTransaction(
		{
			from: src,
			value:chain3.toSha(amount,'mc'),
			to: tgtaddr,
			gas: "2000000",
			gasPrice: chain3.mc.gasPrice,
			data: strData
		});
		
	console.log('sending from:' + 	src + ' to:' + tgtaddr  + ' amount:' + amount + ' with data:' + strData);
}

function sleep(milliseconds) {
    var start = new Date().getTime();
    for (var i = 0; i < 1e7; i++) {
      if ((new Date().getTime() - start) > milliseconds){
        break;
      }
    }
}
```