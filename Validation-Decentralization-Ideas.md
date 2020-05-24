## Dictionary
**Node** - Free TON Node

**Signer** - Free Ton Node which holds the keys for signing transactions, lightweight node that doesn’t require to be synced with blockchain

**Validator** - Signer which also might originate the transactions with full blockchain sync

**Keypair** - seed phrase or pubkey/secret pair used to sign the transactions
**Confirmator** - Holder of one of the keypairs

**Simple wallet** - Free TON wallet without multisig

**Multisig wallet** - Free TON wallet with multisig

**Failover/Redundant setup** - setup where if one of the nodes fails (due to power outage, network ddos attack or other reasons) the system automatically switches governance to other nodes.
 

## Goals
For the purpose of generalizing this specification we assume that we are acting in centralized environments like Amazon AWS, DigitalOcean, Heroku, etc but with decentralised agents, where 2 or more parties might control the keys in equal or unequal proportions or in other words decentralized validator setup acting over centralized environment lika AWS to proceed with centralized staking on decentralized blockchain environment.

The major goal is to make redundant and failover setup of two or more validators with multisig wallets, minimum viable setup and maximum possible uptime and security.
The expected SLA of setup is 99.99% based on SLA of data centers like Amazon AWS, DigitalOcean and alike.

This specification doesn’t cover OS and SSH security issues. For these refer to google and articles like https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1804

It also doesn’t cover installation and configuration of nodes and wallets, for this refer to TON Labs github https://github.com/tonlabs

It also doesn’t cover choice of co-locations or hardware, the only good suggestion here is trying to distribute nodes on different networks and/or co-locations to minimize risk of 2 or more nodes failover due to co-location power outage or massive networks ddos attacks.


## General Idea
The major idea is that two nodes might be insufficient to provide setup with desired goals in mind, due to the fact that if we need two nodes at least to sign the transactions and one fails the validation is stuck, which make it similar to Raid 0 https://en.wikipedia.org/wiki/RAID#RAID_0.
To continue this Raid analogy, the more or less optimum in terms of efficiency and redundancy today are Raid 4 to 6 depending on the level of redundancy and efficiency needed. Without any references here we might assume that Raid 5 is probably the most widely used today and is the closest analogy to the proposed setup, though we have to bare in mind the analogy is purely theoretical and is brought here for the sake of better understanding.

The main difference with the Raid 5 analogy though is that we don’t treat nodes equally in our setup and each node can be either Validator (heavyweight) or Signer (lightweight). The reason for this is that we don’t have to impose on us the limitations of conventional hard drives, which are hardly limited by hardware controller capabilities, therefore have limited ability to perform complicated governance (this is usually done on OS level or by specialized software from companies like Amazon, Synology, Qnap etc). Another good exercise would be to draw analogies to Amazon S3 architecture, distributed databases like DynamoDB and distributed message brokers like Kafka, but we’ll stop it here and leave it at the reader’s discretion.

## Setup proposal
So for obvious reasons 2 nodes are not enough for viable redundant setup. Let’s explore 3-node setup.

Let’s assume for the moment that 2 nodes of 3 will be Validators and the third node will be the Signer.
Bearing in mind “no simple wallets” idea for simplicity sake at the moment let’s assume as well that we have just 1 multisig wallet to operate with.
(this setup is similar to minimum Raid 5 setup with 3 disks, where however one node is used just for parity purposes only, not possible in classical Raid 5 setup)

On picture 1 there is a diagram of how this setup looks like. Let’s research how this setup might work. If both validators fail the situation is messy but can be solved potentially by adding more validators in future. If the signer fails, because each validator acts also as a signer, that won’t ruin the validation cycle. If 1 validator and 1 signer fails, we are in trouble again but again this can be solved by adding more signers and/or validators. The conclusion is that this system is definitely more failover than 2-node system but still intolerant to more than one node failover. 

So for now let’s call it **2-1 node setup** , meaning that we have 3-node system with 2 validators and 1 signer (or b-c node setup with b validators and c signers).

[Picture 1. 2-1 node setup](https://www.dropbox.com/s/k3dtx4708qx1iqh/Free%20TON%20Multi%20Validator%20Setup.jpg)


## Multisig wallets

To continue further we need first to understand how multisig wallets might be configured to assist us with the overall redundant and secure validator setup.
We won’t again cover technical aspects of multisig wallet setup and their operation, for this refer to Ton Labs documentation.

We’ll use notation **x/y confirmators**, which refers to x required confirmators out of y possible.
We also won’t be covering situations where x < y/2 for now, as obviously it’s more insecure and theoretically might work with big a-b-c node setups but contradicts the goal of this specification - the smallest possible a-b-c setup.

Again the simplest possible setup besides simple wallet is setup with 2/2 confirmators. Which works well in general cases but for 2-1 validator setup means that at least one key will be shared between 2 nodes and failure of the node with just one unique key would bring the system to inability to sign the transactions. The other extreme is sharing both keys between all nodes but it basically turns such multisig into “complicated simple wallet”.

Next option is 2/3 confirmators. If 2 validators and 1 signer each hold unique keypair, it seems like a good redundant setup. For 3/3 confirmators and 1 keypair holder it’s not the case anymore because in case of 1-node failure the confirmation stops but at least the origination doesn’t. For 3/3 confirmators the option is to distribute two keys to each node, which would basically turn it into 2/3 confirmators with one keypair for a node but with some extensibility in future in mind.
Again let’s give it a name **x/y-m-n multisig setup** where x is the number of required confirmation in multisig wallet, y is the total number of keypairs, m is the number of keypairs on validators, n is the number of keypairs on signer node. If m=n, the short version is x/y-z multisig setup (see picture 2). 
Note. m+n shouldn’t be necessary equal to y, as some keys might be shared among validators and/or signers.

Not diving deep in math and statistics based on empirical evidence for 3 confirmators the best setup for our goals seems to be 2/3 - 1 - 1 setup (or simply 2/3 - 1 setup). All options of 3/3-2-2 (or simply 3/3-2 setup) or 3/3 - 2 - 1 don’t give any benefits for redundancy but in terms of security are worse because losing any node to an attacker would lead to expose two of three keys instead of 1 in case of 2/3 - 1 multisig setup.

[Picture 2. x/y-m-n multisig setup](https://www.dropbox.com/s/roizretetpfuoyk/Free%20TON%20Multi%20Validator%20Setup%281%29.png)


## Multiple Multisig wallets
Another good option to enhance security and failover is to have multiple multisig wallets spread across a-b-c node setup. That’s definitely raises the complexity of setup and multiplies number of possible setups tenfolds but it’s still worth exploring some ideas in final desirable goal of achieving minimum viable secure redundant validator setup.

So first good idea is to separate the zerostate wallet from validator wallets. The benefits are obvious, losing any or all nodes won’t lead to loss of all funds and it would give flexibility for multisig valditaros setup in choice of x/y-m-n numbers whereas for zerostate wallet the strategy might be completely different (including simple wallet)) and might serve other goals and purposes.
Next obvious thing by definition is that signers don’t have their separate wallets, they only confirm transaction on existing ones.

Which brings us to the fact that in a-b-c setup, number of validator wallets w <= b. Which brings us to new notation 
**b-c/w node setup**, which becomes simply b-c setup when w = 1.

So for 2-1 setup, we might have either 1 or 2 validator wallets. For 1 wallet we did a small research so far, for 2 wallet setup things get dirty and complicated. We’ll explore it later and here will just put some limitations. 
The major limitation is symmetry, let’s consider all validators to be equal and each wallet for node setup to have identical x/y-m-n multisig setup. Symmetry also applies to validators setup, all should have equal number of keypairs, the same applies to signers. 

Note. It seems that number w different from a, b, or b/2 doesn’t bring any sufficient benefits to security but definitely raises the complexity of maintenance.

## Staking
Staking also brings the limitations to possible setups as stakes are returned only after the new election cycle starts, meaning that in order to participate in the next staking cycle, the good strategy is to use less than half of total validator stake. 

## Proposed setup
Currently the proposed setup is 2-1/2 node setup with 4/5 - 3 - 1 multisig setup (see picture 3), where Validator 1 and Validator 2 share 1 key for each wallet, and Signer has unique key for each wallet. Which is similar to what we have researched earlier but makes validator and signer nodes asymmetrical in number of keypairs held. It would also allow easier in future to bring more signer nodes if needed and scale it to 2-2/2 node setup for example. It gives more flexibility to configuration of validator nodes and keypairs obviously than 2/3 -1 setup without losing any security or redundancy. 3/5-3-1 or 4/5-3-2 multisig wallet setup might also be a good alternative to proposed setup but needs more statistical research, as well as 2-1 node setup.

[Picture 3. 2-1/2 node with 4/5-3-2 multisig setup](https://www.dropbox.com/s/3nlzhxyr6ii7cmx/Free%20TON%20Multi%20Validator%20Setup%282%29.png)

## Automation

With this ideas in mind 3 scripts for automation are proposed, so each validator can independently and securely recover stakes, make new stakes and sign other transactions based on some criterias, as destination address for example or signsRequired attributes.

For proposed setup it might work as so:
1. Validator 1 during new elections initiated 1 transaction for stake recovery, 1 transaction for new stake and signs these transactions with 2 or 3 keys. Validator 2 does the same.
2. Validator 1 continuosly monitors for Validator 2 transactions and signs them with his keys, Validator 2 does the same for Validator 1 transactions. Each validator can filter transaction based on their criterias as mentioned above.
