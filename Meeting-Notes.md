## 2021-12-21

### Members
1 full-stack developer has been offered, 1 front-end developer is waiting for the last interview, 2 back-end developers are waiting for the first interview.


### Accuracy of Data
Two problems about the accuracy of godwoken have been exposed: https://github.com/nervina-labs/ckb-wallet-and-explorer/issues/18
1. qualitatively, godwoken needs progress to fetch token metadata, such as name, symbol, decimal, max supply: https://github.com/nervina-labs/ckb-wallet-and-explorer/issues/16
   - for a bridged token, the information should be submitted by its project team;
   - for a native token, necessary information should be specified in the smart contract.
2. quantitatively, godwoken needs a strategy to update token distribution
   - for a bridged token, the native RPC `gw_get_balance` works
   - for a native token, the `abi` of its contract is required to call the `balanceOf`-like method when `{transfer} event` emits.

To achieve the goals above, a workflow of verifying token metadata and source code of smart contracts is mandatory.

The way etherscan gethering token metadata and contract source code: https://github.com/nervina-labs/ckb-wallet-and-explorer/issues/16#issuecomment-997721368

### API Service
API service of etherscan: https://github.com/nervina-labs/ckb-wallet-and-explorer/issues/14

### TODO
Find out the timing to update bridged token, log system is preferrable.