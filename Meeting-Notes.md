## 2021-12-28

### Members
1 Ruby/Elixir developer has accepted the offer and will join us by 2022-02-07, he is now learning about blockchain and ckb;
1 Tester has accepted the offer and will join us by 2022-01-04, she has some basic knowledge about blockchain and will start to learn ckb soon;
1 Full-stack developer is waiting for the final interview.

### Neuron
1. 4 deps used for dev are bumped, deps about compiler will be bumped next week;
2. There are 2 more pieces of feedback about the mis-transfer of sudt assets received. We are going to support unofficial sudt assets in neuron-lite. For now, we simply tell them to wait for the new tool which should be released by 2022-05-20;
3. Neuron will fix the recognization of unofficial sudt assets by yuche when flash-signer is done.

### CKB Explorer

1. Deployment on our service is delayed to 2021-12-31, and CI/CD will be configured later.

### Godwoken Explorer

1. Add progress of registering tokens and contracts;
2. Got the source code of Yokaiswap, but it's not officially submitted by their team. For now, we will display tx details by its abi;
3. Fix accuracy problems of native token and bridged token by requesting the node directly, it has performance risk;
4. New list of minting/burning bridged token should added;
5. Godwoken Group considers to add a new type of log for notifying deposit and withdrawal;
6. Some users ask for the yokai transfer list of a specific account, we will update it first;
7. Performance of godwoken explorer for the testnet:
  1. 400 blocks delayed when each block contains 200 txns;
  2. There're 30M txns on the testnet and queries are slow.
8. Three UI utilities are researched(Google, Microsoft, IBM), Microsoft and IBM's UI utilities have potential copyright risks so the one from Google will be adopted, but won't follow its material design guide.
9. Mingchange is not familiar with the log system of Ethereum, the optimization from log system will be postponed.

---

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