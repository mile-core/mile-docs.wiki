<!--ts-->
   * [OS Supported](#os-supported)
   * [System Requirements](#system-requirements)
   * [Installation from rpm files](#installation-from-rpm-files)
   * [Uninstall rpm](#uninstall-rpm)
   * [Configure YUM](#configure-yum)
   * [Downloads only](#downloads-only)
   * [Join Mile Testnet](#join-mile-testnet)
   * [Download and compile cli wallet](#download-and-compile-cli-wallet-to-manage-your-wallet-and-node-wallet-state-supported-also-ubuntu-and-osx)
<!--te-->

## OS Supported
  * Linux Centos 7.x

## System Requirements 
### Minimum 
  * 2 GB RAM
  * 1 CPU core
  * 60GB HDD

### Recommended
  * 8 GB RAM
  * 8 CPU cores
  * 512GB SDD 

## Installation from rpm files

### Install Node 
    $ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mile-0.4x-46.x86_64.rpm?raw=true # install binaries 
    $ rpm -qi mile # check installations

### Install Mile Shell 
    $ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mileshell-0.4x-1.x86_64.rpm?raw=true
    $ rpm -qi mileshell 

## Uninstall rpm
### Uninstall Mile Node 
    $ rpm -e mile

### Uninstall Mile Shell 
    $ rpm -e mileshell

### Update Mile Node and Shell from RPM
    $ rpm -Uvh https://github.com/mile-core/mile-files/blob/master/mile-0.4x-46.x86_64.rpm?raw=true
    $ rpm -Uvh https://github.com/mile-core/mile-files/blob/master/mileshell-0.4x-1.x86_64.rpm?raw=true

## Configure YUM 

### Add yum repo
    $ vi /etc/yum.repos.d/mile.repo 

### Copy and paste to mile.repo file
    [mile]
    name=Mile Unity Foundation
    gpgcheck = 0
    enabled=1 
    baseurl=https://repo.mile.global/mainnet/

### Run yum install
    $ yum install mile
    $ yum install mileshell

## Downloads only
### Node rpm file
    $ wget https://github.com/mile-core/mile-files/blob/master/mile-0.4x-46.x86_64.rpm?raw=true

### Shell rpm file
    $ wget https://github.com/mile-core/mile-files/blob/master/mileshell-0.4x-1.x86_64.rpm?raw=true

## Join Mile Testnet 
### Download testnet genesis block
    $ wget https://github.com/mile-core/mile-files/blob/master/genesis_block_testnet.txt?raw=trueto 

### Replace genesis block
    $ cp ./genesis_block_testnet.txt  /etc/mile/genesis_block.txt
 
**Note:** Mainnet Genesis block is already included in rpm package above

## Download and compile [cli wallet](https://github.com/mile-core/mile-csa-jsonrpc-client) to manage your wallet and node wallet state supported also Ubuntu and OSX
```bash
$ ./mile_cli_wallet --help
Allowed options:
  --help                                produce help message
  --debug                               print debug messages
  -w [ --wallet ] arg                   create wallet from random (-w "random")
                                        or secret phrase
  -u [ --url ] arg (=http://lotus000.testnet.mile.global/v1/api)
                                        RPC url
  -m [ --method ] arg                   blockchain command
  -p [ --params ] arg (={})             blockchain params
  -r [ --reconnections ] arg (=3)       try to connect again reconnection times
                                        if any connection error occurred

Methods: 
	get-blockchain-info 
	get-blockchain-state 
	get-network-state 
	get-nodes 
	get-current-block-id 
	get-block --params '{"id":1}'
	get-wallet-state --params '{"public-key": "...bHqSm8WTuY3gB9UXD..."}' 
	get-wallet-transactions --params '{"public-key": "...bHqSm8WTuY3gB9UXD..."}' 
	send-transfer --params '{"private-key": "...bHqSm8WTuY3gB9UXD...", "to":"...pXg1MF4qxZTEsL..", "amount": "100", "asset-code":0, "description":"send my money back!"}' 
	send-emission --params '{"private-key": "...bHqSm8WTuY3gB9UXD...", "asset-code":0}'
	register-node --params '{"private-key": "...bHqSm8WTuY3gB9UXD....", "amount": 10000.00, "address": "xxx.yyy.zzz.www"}'
	unregister-node --params '{"private-key": "...bHqSm8WTuY3gB9UXD...."}'
	vote-for-rate -p '{"private-key": "...bHqSm8WTuY3gB9UXD....", "amount": 1.21}'
```

# Register Master Node
To start XDR minting on your wallet you must create <name-of-your-wallet>.wallet file with private and public key. 

### Create wallet file contains private and public keys
    $ mile_cli_wallet -o -w random > ./<name-of-your-wallet>.wallet

### Then copy this file on node host
    $ scp ./node.wallet root@<your.node.address>:/etc/mile/wallets/

The minimum deposit amount on *the wallet* should be at least 10.000 XDR. 

### Make an emission center
To issue the XDRs you have to have some MILE coins. You can [buy MILE at the open market](https://github.com/mile-core/mile-docs/wiki/faq#how-i-can-buy-mile). Also you can manage transfers with [MILE Wallet](https://wallet.mile.global/). Then you should make emission of XDR (lock MILE) with amount what you intend to lock on your node.
    $ mile_cli_wallet -u https://lotus000.i.mile.global/v1/api -m send-emission -p '{"private-key": "the private key of your node wallet", "asset-code":10000}'

### Check the wallet state
    $ mile_cli_wallet -u https://lotus000.i.mile.global/v1/api -m get-wallet-state -p '{"public-key": "the public key of your node wallet"}' 

Also you can check the wallet state on [MILE Wallet](https://wallet.mile.global/) or [Mile Explorer](https://explorer.mile.global/). Transaction can be rejected by blockchain. The current version of the cli wallet does not support transaction completions, so if state of your node wallet is not changed during next 3 blocks you should repeat this operation. 

### Register Master Node Completion 
    $ ./mile_cli_wallet -u https://lotus000.i.mile.global/v1/api -m register-node -p '{"private-key": "the private key of your node wallet", "amount": 10000, "address":"your.node.ip.address"}'
 
Then you should check your node wallet state to make sure your node is still a Master Node of MILE blockchain.

###  Checking Node state
    $ mile_cli_wallet -u https://lotus000.i.mile.global/v1/api -m get-wallet-state -p '{"public-key": "the public key of your node wallet"}' 

Response looks like this:

`{"address":"your.node.ip.address","balance":[{"amount":"....","code":"0"},{"amount":".....","code":"1"}],"exist":"1","preferred-transaction-id":"981444529","tags":["Node"]}`, where **tags** must contain "Node" world. 

Safe trip!