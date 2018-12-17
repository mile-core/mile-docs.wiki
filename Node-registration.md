# Node registration 

To register node you need to lock **10 000—100 000 XDR** on the node. That is, you have to have [wallet](#create-wallet) with proper amount in XDR or [MILE](#issue-xdr-with-mile) deposited. You can buy MILE on the [open market](https://github.com/mile-core/mile-docs/wiki/faq#how-i-can-buy-mile).   

## Create Wallet
You can create new wallet or add your existing wallet to database.

### Create New Wallet

```
[chaos@mile]> create local wallet <wallet_name> [password <password>]
```
Where:<br>
`<wallet_name>` – wallet name you want to set<br>
`<password>` – wallet password you want to set (password is optional, but it is highly recommended)<br>

This command will generate private and public keys and create a new wallet with them. File wallet_name.wallet will be created in the current directory.

Output:

```
Private Key: "xxxxxxxxxxxxxxx"
Public Key : "xxx"
```

### Add Existing Wallet

If you already have a wallet:

```
[chaos@mile]> create local wallet from keys <wallet_name> public key <public_key> private key <private_key> [password <password>]
```
Where:<br>
`<wallet_name>` – wallet name you want to set<br>
`<public_key>` – public key of your existing wallet<br>
`<private_key>` – private key of your existing wallet<br>
`<password>` – wallet password you want to set (password is optional, but it is highly recommended)<br>

This command will create a new wallet from your existing public and private keys. File wallet_name.wallet will be created in the current directory.

### Check Wallet State

To check your wallet state in Mile Shell use one of two commands:

* Get local wallet state command

 ```
[chaos@mile]> get local wallet state <wallet-name>
``` 
Where:<br>
`<wallet_name>` – your wallet name

* Get local wallet state command

 ```
[chaos@mile]> get wallet state key <public_key>
``` 
Where:<br>
`<public_key>` – public key of your wallet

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

**Note:** You can also check your wallet state on [Wallet](https://wallet.mile.global/wallet_info) or [Explorer](https://explorer.mile.global/wallet) websites.

## Issue XDR with MILE
If you have no XDR but you have MILE you can issue XDR with MILE with no commission fee for this transaction:

```
[chaos@mile]> emission transaction mile local <wallet_names> [password <password>]
```
Where:<br>
`<wallet_names>` – your local wallet name<br>
`<password>` – your local wallet password (if there is one)

This command will lock MILE and emit XDR in your wallet in amount corresponding to current MILE/XDR rate (check [current rate](mile-shell-commands#blockchain-state)). Upon completion check your [wallet state](#check-wallet-state) to make sure XDR appear in the wallet. Otherwise repeat the operation as transaction can be rejected by blockchain.

**NOTE:** All MILE assets in your wallet will be locked. You will be able to unlock MILE by submitting proper XDR amount according to current MILE/XDR rate (reverse emission of MILE with XDR). 0,2% in XDR is charged for that [operation](mile-shell-commands#update-emission). 

You can start emission with any amount in MILE. You will not be able to issue XDR with MILE if you have already locked MILE in this wallet. 

For more information about *emission transaction* command see [Mile Shell Commands](mile-shell-commands#emission). 

## Register Node

```
[chaos@mile]> register node with amount transaction local wallet <wallet_name> address <address> amount <amount> [password <password>]
```
Where:<br>
`<wallet_name>` – your local wallet name with proper XDR amount<br>
`<address>` – your node static IP address<br> 
`<amount>` – amount of XDR (10 000 — 100 000 XDR) you wish to deposit to register your node<br> 
`<password>` – your local wallet password (if there is one)

This command will register an active node on specified IP address with selected amount of XDR as a deposit with no commission fee for this transaction. 

The amount of XDR set during registration will be locked in the wallet, therefore it will not be possible to make any transactions with this amount unless you [unregister the node](mile-shell-commands#unregister-node) (commission fee of 10 XDR is charged for that operation).

**Note:** The amount of XDR deposited to register the node can only be set once and can not be updated for this node. To update the amount of XDR you need to unregister node and then register it again.

For more information about *register node* command see [Mile Shell Commands](mile-shell-commands#register-node). 

Upon completion of registration check your [wallet state](#check-wallet-state) to make sure tag "Node" and node IP address appeared in your wallet.