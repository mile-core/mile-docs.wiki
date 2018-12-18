Download testnet genesis block:

```
$ wget -O genesis_block_testnet.txt https://github.com/mile-core/mile-files/blob/master/genesis_block_testnet.txt?raw=true 
```

Replace existing mainnet genesis block:

```
$ cp -f ./genesis_block_testnet.txt  /etc/mile/genesis_block.txt 
```

You can use Mile Shell to manage your test node. [Testnet Wallet]( https://wallet.testnet.mile.global) for managing your wallet as well as [Testnet Explorer](https://explorer.testnet.mile.global) for blockchain monitoring are also avaliable in testnet.