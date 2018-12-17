* [Start Shell Options](#start-shell-options)
* [Help](#help)
* [Settings](#settings)
* [Node Wallet](#node-wallet)
* [Local Wallet](#local-wallet)
* [Blockchain Operations](#blockchain-operations)
* [Blockchain Transactions](#blockchain-transactions)

## Start Shell Options

```
$ shell.chaos
```
Options:<br>
`-h [ --help ]` - show help screen<br>
`-v [ --version ]` - show shell version<br>
`-i [ --ip ]` - IP address (127.0.0.1 by default)<br>
`-p [ --port ]` - port (4010 by default)<br>
`-n [ --name ]` - client name ("sumus" by default)<br>
`-l [ --local_wallet_command ]` - enter local wallet command<br>
`-r [ --reconnect ]` - enter local wallet command<br>
`-s [ --script ]` - use script file<br>

## Help

To see Mile Shell help commands type: 

```
[chaos@mile]> help
```

Output:

```
| N: | Section name:        | Content:                         |
|----+----------------------+----------------------------------|
|  0 | settings             | Settings for shell               |
|  1 | node wallet          | Settings for node wallet         |
|  2 | local wallet         | Settings for local wallet        |
|  3 | blockchain           | Blockchain operations            |
|  4 | transaction          | Binary transaction               |
|----+----------------------+----------------------------------|

Type 'help <N>' or 'help <Section name>' to see commands

```
Type:<br>
`help 0` or `help settings` – show help on [settings](#settings) commands <br>
`help 1` or `help node wallet` – show help on [node wallet](#node-wallet) commands (**not recommended** to use this commands as node wallet commands are for blockchain developer purposes only)<br> 
`help 2` or `help local wallet` – show help on [local wallet](#local-wallet) commands<br>
`help 3` or `help blockchain` – show help on [blockchain operations](#blockchain-operations) commands<br>
`help 4` or `help transaction` – show help on [blockchain transactions](#blockchain-transactions) commands<br>

## Settings

* [`shell version`](#shell-version)
* [`shell set block event disable|enable`](#blockchain-event-enabledisable)
* [`shell set show transaction digest disable|enable`](#transaction-digest-enabledisable)
* [`shell settings`](#shell-settings)

### Shell Version

```
[chaos@mile]> shell version
```
Output:

```
Blockchain version  : <blockchain version>
Shell version       : <shell version>
Git branch          : <git branch>
Git commit hash     : <hash>
Build date          : <yyyy-mm-dd>
Network lib version : <lib version>

```

### Blockchain event enable/disable

```
[chaos@mile]> shell set block event disable|enable
```
`disable` or `enable` event message when new block is created.

### Transaction digest enable/disable

```
[chaos@mile]> shell set show transaction digest disable|enable
```
`disable` or `enable` event message when transaction is created.

### Shell settings

```
[chaos@mile]> shell settings
```

Show status of shell settings.

Output:

```
New block event is      : <enable/disable>
Show transaction digest : <enable/disable>
```

## Node Wallet

**Node wallet commands are intended for developer purposes only**

## Local Wallet

* [`create local wallet <wallet_name> [password <password>]`](#create-local-wallet)
* [`create local wallet from keys <wallet_name> public key <public_key> private key <private_key> [password <password>]`](#create-local-wallet-from-keys)
* [`get local wallet keys <wallet_name> [password <password>]`](#get-local-wallet-keys)
* [`no local wallet <wallet_name> [password <password>]`](#delete-local-wallet)
* [`no password local wallet <wallet_name> password <password>`](#delete-local-wallet-password)
* [`change password local wallet <wallet_name> [old password <password>] [new password <password>]`](#change-password-for-local-wallet)
* [`get local wallet state <wallet_name>`](#get-local-wallet-state)
* [`get local wallet transaction <wallet> count <count>`](#get-local-wallet-transactions)
* [`get local wallet list`](#get-local-wallet-list)

### Create local wallet

```
[chaos@mile]> create local wallet <wallet_name> [password <password>]
```
Where:<br>
`<wallet_name>` – wallet name you want to set<br>
`<password>` – wallet password you want to set<br>

Create new local wallet.

### Create local wallet from keys

```
[chaos@mile]> create local wallet from keys <wallet_name> public key <public_key> private key <private_key> [password <password>]
```
Where:<br>
`<wallet_name>` – wallet name you want to set<br>
`<public_key>` – public key of your existing wallet<br>
`<private_key>` – private key of your existing wallet<br>
`<password>` – wallet password you want to set<br>

### Get local wallet keys

```
[chaos@mile]> get local wallet keys <wallet_name> [password <password>]
```
Where:<br>
`<wallet_name>` – existing local wallet name<br>
`<password>` – password for the existing local wallet<br>

Shows public and private keys for existing local wallet.

Example output:

```
Private Key: "xxxxxxxxxxxxxxx"
Public Key : "xxxx"

```

### Delete local wallet

```
[chaos@mile]> no local wallet <wallet_name> [password <password>]
```
Where:<br>
`<wallet_name>` – local wallet name<br>
`<password>` – password for the local wallet<br>

### Delete local wallet password

```
[chaos@mile]> no password local wallet <wallet_name> password <password>
```
Where:<br>
`<wallet_name>` – local wallet name<br>
`<password>` – password for the local wallet<br>

### Change password for local wallet

```
[chaos@mile]> change password local wallet <wallet_name> [old password <password>] [new password <password>]
```
Where:<br>
`<wallet_name>` – local wallet name<br>
`old password <password>` – old password for the local wallet<br>
`new password <password>` – password for the local wallet you want to set<br>

### Get local wallet state

```
[chaos@mile]> get local wallet state <wallet_name>
```
Where:<br>
`<wallet_name>` – local wallet name<br>

Output:

```
Wallet                  : "<your wallet name>" or "<your wallet public key>" 
xdr                     : "<your wallet XDR balance>"
Freeze XDR              : "<amount of XDR locked for node registration>"
mile                    : "<your wallet MILE balance>"
Freeze MILE             : "<amount of MILE locked XDR emission>"
Tags                    : "Node"
Last transaction id     : "xxxxxxx"
Is transactions exist   : "yes"

``` 
`Freeze XDR`, `Tags` – appear only if you have a registered node.<br>
`Freeze MILE` - appear only if you made emission transaction to issue XDR with MILE. 

### Get local wallet transactions

```
[chaos@mile]> get local wallet transaction <wallet> count <count>
```
Where:<br>
`<wallet>` – local wallet name<br>
`<count>` – number of transactions that will appear (starting from most recent)<br>

Shows list of transactions made with this local wallet.


### Get local wallet list

```
[chaos@mile]> get local wallet list
```
Shows list of local wallets.

Output:

```
# 0:  <wallet 1 name>
# 1:  <wallet 2 name>
# 2:  <wallet 3 name>
...
```

## Blockchain Operations

* [`get wallet state key <public_address>`](#get-wallet-state-by-public-key)
* [`get wallet transaction key <public_address> count <count>`](#get-wallet-transactions-by-public-key)
* [`get blockchain state`](#blockchain-state)
* [`get blockchain info`](#get-blockchain-info)
* [`get blockchain nodes`](#get-list-of-nodes)
* [`get blockchain current block id`](#get-current-block-id)
* [`get block by digest <Digest>`](#get-block-by-digest)
* [`get block by id <N>`](#get-block-by-id)
* [`sync blockchain`](#sync-blockchain)
* [`sync blockchain manual <node_list>`](#sync-blockchain-manually)

### Get wallet state by public key

```
[chaos@mile]> get wallet state key <public_address>
```
Where:<br>
`<public_address>` – public key of a wallet

This command shows the wallet sate.

Output:

```
Wallet                  : "<wallet public key>"
xdr                     : "<wallet XDR balance>"
Freeze xdr              : "<XDR locked to register active node>"
mile                    : "<wallet MILE balance>"
Freeze mile             : "<MILE locked to issue XDR>"
Tags                    : "Node"
Last transaction id     : "transaction ID"
Is transactions exist   : "yes"
```
Where:<br>
`Tags` – appear only if a node was registered with the wallet.<br>
`Freeze MILE` - appear only if emission transaction was made by the wallet to issue XDR with MILE. 


### Get wallet transactions by public key

```
[chaos@mile]> get wallet transaction key <public_address> count <count>
```
Where:<br>
`<public_address>` – public key of a wallet<br>
`<count>` – number of transactions that will appear (starting from most recent)<br>

Shows list of transactions made with this local wallet.

### Blockchain state

```
[chaos@mile]> get blockchain state
```
This command shows the blockchain state.

Output:

```
Blockchain state
Block count               : "<number of blocks in the blockchain>"
Last block digest         : "<block digest>"
Last block merkle root    : "<merkle root>"
Transaction count         : "<number of transactions in the blockchain>"
Node count                : "<number of active nodes>"
Local node                : "yes"
Non empty wallet count    : "<number of nonempty wallets in the blockchain>"
Voting transaction count  : "<number of voting transactions>"
Pending transaction count : "<number of pending transactions>"
Blockchain state          : "<Active/Escort>"
Consensus round           : "<number of consensus rounds in the current block"
Mile courses              : "<the current MILE/XDR rate>"
```

### Get blockchain info

```
[chaos@mile]> get blockchain info
```

Output:

```
Blockchain info
Project name              : "Mile"
Version                   : "<version>"
Base assets               : "<base assets>"
Supported transaction     : "<list of supported transactions>"
Supported assets          : "xdr tokens, mile tokens"
```
### Get list of nodes

```
[chaos@mile]> get blockchain nodes
```
Shows the list of all active nodes with associated wallets and IP addresses. 

### Get current block ID

```
[chaos@mile]> get blockchain current block id
```
Shows current block ID.

### Get block by digest

```
[chaos@mile]> get block by digest <Digest>
```
Where:<br>
`<Digest>` – is the Digest of the block<br>

Shows full info about the block.

### Get block by ID

```
[chaos@mile]> get block by digest id <N>
```
Where:<br>
`<N>` – is the ID of the block<br>

Shows full info about the block.

### Sync blockchain

*TODO: complete this section*

```
[chaos@mile]> sync blockchain [regular|fast]
```
Where:<br>
`regular` – **??????**<br>
`fast` – **??????**<br>

**??????**
 
### Sync blockchain manually

*TODO: complete this section*

```
[chaos@mile]> sync blockchain manual <node_list>
```
Where:<br>
`<node-list>` – **??????**<br>

**??????**

## Blockchain Transactions

* [`register node with amount transaction local|node wallet <wallet_name> address <address> amount <amount> [password <password>]`](#register-node)
* [`unregister node transaction local|node wallet <wallet_name> [password <password>]`](#unregister-node)
* [`emission transaction [mile|xdr] local|node <wallet_names> [password <password>]`](#emission)
* [`update emission transaction local|node wallet <wallet_name> [password <password>]`](#update-emission)
* [`transfer asset transaction [mile|xdr] from local|node <wallet_names> to <public_address> amount <amount> [password <password>] [memo <data>]`](#transfer-asset)
* [`post token rate transaction local|node wallet <wallet_name> amount <amount> [password <password>]`](#post-token-rate)
* [`get token rate transaction local|node wallet <wallet_name> block <blockId> amount <amount> [password <password>]`](#get-token-rate)


### Register node

```
[chaos@mile]> register node with amount transaction local|node wallet <wallet_name> address <address> amount <amount> [password <password>]
```
Where:<br> 
`local` - local wallet<br>
`node` - node wallet **(not recommended to use as this option is for development purposes)**<br>
`<wallet_name>` – existing wallet name that will be associated with the node<br>
`<address>` – your node static IP address<br> 
`<amount>` – amount of XDR (10 000 — 100 000 XDR) you wish to deposit to register node<br> 
`<password>` – the wallet password (if there is one)

Output: transaction digest.

To register a node you need to lock 10 000—100 000 XDR on the node. 

This command will register an [active node](mile-node-documentation#active-consensus-node) on specified IP address with selected amount of XDR as a deposit with no commission fee for this transaction. 

The amount of XDR set during registration will be locked in the wallet, therefore it will not be possible to make any transactions with this amount unless you unregister the node (commission fee of 10 XDR is charged for that operation).

**Note:** The amount of XDR deposited to register the node can only be set once and can not be updated for this node. To update the amount of XDR you need to unregister node and then register it again.

### Unregister node

```
[chaos@mile]> unregister node transaction local|node wallet <wallet_name> [password <password>]
```
Where:<br> 
`local` - local wallet<br>
`node` - node wallet **(not recommended to use as this option is for development purposes)**<br>
`<wallet_name>` – name of the wallet associated with the node<br> 
`<password>` – the wallet password (if there is one)

Output: transaction digest.

This command will unregister the active node and unlock the amount of XDR deposited during node registration. The node will run as a [passive node](mile-node-documentation#passive-node).

**Note:** 10 XDR will be charged as a commission fee for this trabsaction. 

### Emission

```
[chaos@mile]> emission transaction [mile|xdr] local|node <wallet_names> [password <password>]
```
Where:<br> 
`mile` - lock MILE tokens to issue XDR<br>
`xdr` - submit XDR tokens to unlock MILE<br>
`local` - local wallet<br>
`node` - node wallet **(not recommended to use as this option is for development purposes)**<br>
`<wallet_names>` – name of the wallet 
`<password>` – the wallet password (if there is one)

This command will lock selected tokens (MILE or XDR) and issue the pair tokens in amount corresponding to current MILE/XDR rate.

Output: transaction digest.

**Note:** The commission fee for issuing XDR is zero. The commission fee for unlocking MILE with XDR is 0,2% in XDR. 

Example:

```
[chaos@mile]> emission transaction mile local <your_wallet_name> password <xxxx>
```
Will lock MILE and issue XDR.

```
[chaos@mile]> emission transaction xdr local <your_wallet_name> password <xxxx>
```
Will unlock MILE with XDR.

### Update emission

```
[chaos@mile]> update emission transaction local|node wallet <wallet_name> [password <password>]
```
Where:<br> 
`local` - local wallet<br>
`node` - node wallet **(not recommended to use as this option is for development purposes)**<br>
`<wallet_name>` – name of the wallet<br> 
`<password>` – the wallet password (if there is one)

Output: transaction digest.

In case MILE/XDR rate has grown this command will emit additional XDR with your locked MILE in the amount of the difference between current MILE/XDR rate and the rate as of the initial emission or previous emission update. 

**Note:** Commission fee for update emission transaction is 0,2% in XDR. The fee is charged even if MILE/XDR rate dropped. 0,02 XDR will be charged for the transaction if there was no change of rate.

### Transfer asset 

```
[chaos@mile]> transfer asset transaction [mile|xdr] from local|node <wallet_names> to <public_address> amount <amount> [password <password>] [memo <data>]
```
Where:<br> 
`mile` - transfer MILE tokens<br>
`xdr` - transfer XDR tokens<br>
`local` - local wallet<br>
`node` - node wallet **(not recommended to use as this option is for development purposes)**<br>
`<wallet_names>` – name of the wallet<br> 
`<public_address>` – public key of the recipient wallet<br>
`<amount>` – the amount of assets that will be transfered<br>
`<password>` – the sender wallet password (if there is one)<br>
`<data>` – memo message

Output: transaction digest.

This command will transfer selected assets to the indicated wallet.

**Note:** Commission fee for XDR transfer is zero. Commission fee for MILE transfer is 0,01% in MILE. 

### Post token rate

```
[chaos@mile]> post token rate transaction local|node wallet <wallet_name> amount <amount> [password <password>]
```
Where:<br> 
`local` - local wallet<br>
`node` - node wallet **(not recommended to use as this option is for development purposes)**<br>
`<wallet_name>` – name of the wallet<br> 
`<amount>` – suggested MILE/XDR rate<br>
`<password>` – the wallet password (if there is one)

Output: transaction digest.

This command will post your vote for the next MILE/XDR rate. You can vote only once a day. Recurring voting during one day will be rejected.  

### Get token rate

```
[chaos@mile]> get token rate transaction local|node wallet <wallet_name> block <blockId> amount <amount> [password <password>]
```
**This option is for development purposes**

## Exit shell

```
[chaos@mile]> exit
```