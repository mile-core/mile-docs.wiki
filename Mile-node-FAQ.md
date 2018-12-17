## Can I run a node if I don't have MILE or XDR?

You can run a node without locking MILE or XDR in [passive](mile-node-documentation#passive-node) mode, i.e. the node receive the full blockchain, but doesn't receive minting premium and it can't vote for MILE/XDR rate. 

## Can I move node from one host to another?

You can move a passive node to another host without any restrictions.

To move an [active node](mile-node-documentation#active-consensus-node) from one host to another first you should [unregister](mile-shell-commands#unregister-node) it (10 XDR will be charged for that operation), then register it again on the new host.

## Can I run a node if I have MILE, but I don't have XDR?

You can run [emission](mile-shell-commands#emission) transaction to issue XDR with MILE. 


### Do I have to run a node if I want to make transactions with MILE or XDR?

You don't have to run a node to make assets transfer transactions. You can use [Wallet](https://wallet.mile.global/wallet_info) instead.
