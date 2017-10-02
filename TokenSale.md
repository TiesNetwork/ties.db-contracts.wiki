# Description

The contract implements Token Generating Event for Ties.Network. It works in conjunction with [[TieToken]] contract. It handles ether coming to its address issuing TIE tokens to the sender taking into account current bonus. It also provides means of handling other currencies. However to handle other currencies external server is necessary. This server should track transaction in other blockchain, convert it to Ether and call buyAlt function of the contract with the specified target Ethereum address. 

All the received Ether is forwarded to the multisig wallet 0x9cbfbe5ad33246b20b5c2cf07a927b35cdb219c1.

Contract is deployed to mainnet at address: 0x5070832e17e2042754ccd86f28b9d21fcb0e1567 and can be viewed on Etherscan at: https://etherscan.io/address/0x5070832e17e2042754ccd86f28b9d21fcb0e1567

# API
`function price() constant returns (uint)` - returns current price of 1 TIE in wei

`function token() constant returns (address)` - returns the address of TIE token contract. It is defined in constructor and cannot be changed. So it is always 0x999967e2ec8a74b7c8e9db19e039d920b31d39d0

`function owner() constant returns (address)` - returns the owner of the contract which is multisig wallet. 

`function isOpen() constant returns (bool)` - returns true if the TGE is active and false if it is paused.

`function getCurrentBonus() constant returns (uint)` - returns current bonus in percents. For example, 15 is for 15% bonus.

`function getBonus(uint totalSupply) constant returns (uint)` - returns bonus for the specified total amount of TIE tokens sold (`totalSupply`). Returns number of percents. For example 15 for 15% bonus.

`function getTokensAmount(uint etherVal) constant returns (uint)` - returns number of TIE tokens including current bonus that will be issued for payment of `etherVal` ETH. Value returned is the number of 10^-18 fractions of TIE tokens.

`function buy(address to) onlyOpen payable`

Allows to buy tokens to another address `to`, not to the sender address. This works only when `isOpen()` returns true.

`function buyAlt(address to, uint etherAmount, string _txHash) onlyRobot`

Used to buy tokens equivalent to `etherAmount` for altcoins to address `to`. Robot account calls it when payment in other currency arrives. `_txHash` should contain stringified reference to original altcoin transaction.



# Events

`event AltBuy(address holder, uint tokens, string txHash)`

Fires when `holder` buys `tokens` TIEs for bitcoin or another altcoin. `txHash` contains hex-encoded hash of original transaction, most commonly in bitcoin blockchain.
 
`event Buy(address holder, uint tokens)`

Fires when `holder` buys `tokens` TIEs for Ether.

`event RunSale()`

Fires when Token Sale becomes active

`event PauseSale()`

Fires when token sale pauses

`event FinishSale()`

Fires once when token sale is finalized. This is the last event than can be emitted buy this contract. After that it is destroyed.

`event PriceSet(uint weiPerTIE)`

Fires when price of TIE in wei has been set. This is done about once in three hours based on the current ETH rate from coinmarketcap.com.

# Interactive demo
The above functions can be called interactively at https://etherscan.io/address/0x5070832e17e2042754ccd86f28b9d21fcb0e1567#readContract 

# Source code
Source code is here: https://github.com/TiesNetwork/db-contracts/blob/master/contracts/TokenSale.sol

Full source code of deployed contract: https://etherscan.io/address/0x5070832e17e2042754ccd86f28b9d21fcb0e1567#code