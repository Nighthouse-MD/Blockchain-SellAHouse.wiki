1. Create local blockchain with ganache (cmd)
 _generates functioning simulated blockchain with 10 accounts with ETH 100 each_

	`cmd 'node_modules/.bin/ganache-cli'`
	
	
2. Create new Web3 'client' (node inside the contract's repo)
 _interacting with the blockchain_

	`> Web3 = require('web3')`
	`> web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));`
	
 _testing that the web3 instance is connected to the blockchain, this should return the 10 account addresses that were initialised by Ganache_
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
