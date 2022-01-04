# Setting up

1. Create local blockchain with ganache (cmd)
 _generates functioning simulated blockchain with 10 accounts with ETH 100 each_

	`cmd 'node_modules/.bin/ganache-cli'`
	
**Now open another cmd window in the repo, enter node mode** `...\therepo\Blockchain-SellAHouse> node`

2. Create new Web3 'client'
 _interacting with the blockchain_

	`> Web3 = require('web3')`
	`> web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));`
	
_testing connection to the blockchain, should return the 10 account addresses initialised by Ganache_
        `> web3.eth.accounts`
	

3. Compile Contract Code

	`> code = fs.readFileSync('SellAHouse.sol').toString()`
	`> solc = require('solc')`
	`> compiledCode = solc.compile(code)`
	

4. Deploy the contract
	
	`> abiDefinition = JSON.parse(compiledCode.contracts[':SellAHouse'].interface)`
	`> SellAHouseContract = web3.eth.contract(abiDefinition)`
	`> byteCode = compiledCode.contracts[':SellAHouse'].bytecode`
	
	
5. Create an instance

	`> testHouseInstance = SellAHouseContract.new('testHouse', 250000, web3.eth.accounts[3], 100,{data: byteCode, from: web3.eth.accounts[0], gas: 4700000})`







***
# Commands for creating and interacting with a contract instance

### Get account balance
`> web3.eth.getBalance(web3.eth.accounts[6]).toNumber() => goes down from gas payments`

### Create a new contract for selling one house
`> testHouseInstance = SellAHouseContract.new('testHouse', 250000, web3.eth.accounts[3], 100,{data: byteCode, from: web3.eth.accounts[0], gas: 4700000})`
`> testHouseInstance.house()`

### Get the highest offer amount
`> testHouseInstance.getHighestOfferAmount().toNumber()`

### Get the highest offer (from owner address only)
`> testHouseInstance.getHighestOffer({from: web3.eth.accounts[3], gas: 4700000}, (error, result)=>{`
`if(result)`
	`console.log('result: ' + result);`
`if(error)`
	`console.log('error: ' + error);`
`})`

### Make an offer
`> testHouseInstance.makeAnOffer(190000, 50, {from:web3.eth.accounts[6], gas:1000000})`

`> testHouseInstance.makeAnOffer(205000, 50, {from:web3.eth.accounts[7], gas:1000000})`


### Total amount of offers recieved
`> testHouseInstance.totalOffersRecieved().toNumber()`


### Check the house properties
`> testHouseInstance.house()`
`> testHouseInstance.house()[1].toNumber()`


### Sell to the highest bidder (from owner only)
`> testHouseInstance.sellToHighestBidder({from:web3.eth.accounts[3], gas:1000000})`


### Get balance of account with index 0
_this shows the account that paid gas for the creation of this contract instance_

`> web3.eth.getBalance(web3.eth.accounts[3]).toNumber() => goes down from gas payments from creating the contract`

### View a transaction
`> web3.eth.getTransaction(THE_TRANSACTION_ADDRESS)`





***

# Tools used
Remix: online Solidity compiler: Remix.ethereum.com

Ganache cli (Truffle framework) for creating the local in memory blockchain, Web3 'client' for interacting with it
https://truffleframework.com/ganache

Solidity compiler
http://solidity.readthedocs.io/en/v0.4.24/installing-solidity.html

=> or use truffle compiler (js) https://truffleframework.com

VSCode + Solidity plugins

