# Description

The contract implements TIE token. Supports ERC20 and ERC223 standards. Deployed to mainnet at address: 0x999967e2ec8a74b7c8e9db19e039d920b31d39d0 and can be viewed on Etherscan at: https://etherscan.io/token/0x999967e2ec8a74b7c8e9db19e039d920b31d39d0

* Name: TieToken
* Symbol: TIE
* Maximum total supply: 200 mln TIEs
* Decimals: 18 (the minimal fraction is 10^-18 TIE)

# API

For [ERC20](https://github.com/ethereum/eips/issues/20) and [ERC223](https://github.com/ethereum/eips/issues/223) standards see corresponding EIPs.

`function transferEnabled() constant returns (bool)` - returns true if transfer of tokens between accounts is enabled.

`function transferAndPay(address to, uint value, bytes data) payable` - performs transfer of `value` tokens to address `to`. Allows to specify optional `data` that can be processed by receiving contract. Allows to send ETH along with TIEs.

# Interactive demo

You can call the constant functions from the above API interactively here: https://etherscan.io/token/0x999967e2ec8a74b7c8e9db19e039d920b31d39d0#readContract

# Source code
Source code: https://github.com/TiesNetwork/db-contracts/blob/master/contracts/TieToken.sol

Full source code of deployed contract: https://etherscan.io/address/0x999967e2ec8a74b7c8e9db19e039d920b31d39d0#code
