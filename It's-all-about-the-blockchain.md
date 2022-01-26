## What is a blockchain and how does it work?

In simple terms a blockchain is a shared and immutable ledger in which transactions and assets can be tracked within the network.
<br>
<br>
Those assets can be money (e.g. Cryptocurrencies), estates, patents, digital licenses (e.g. NFT) etc.
<br>
In this sense virtually anything of value can be tracked and traded on a blockchain. But how does it work?
<br>
<br>
The first and most important thing to know about a blockchain is, that it's decentralized. This means that the blockchain is not "stored" on a single server or node.
<br>
A blockchain runs on lots of different computers and servers and is therefore more secure against a data breach because an attacker couldn't possibly steal or manipulate all the data.

![Blockchainexplained](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fintellipaat.com%2FmediaFiles%2F2019%2F02%2FBlockchain-05.jpg&f=1&nofb=1)
<br>
<br>
This images shows how the blockchain works, the first step is a user requesting a transaction (making a transaction). A non verified block is now being created.
<br>
The block is then broadcasted to all nodes in the blockchain network. The nodes then validate the transaction / block.
<br>
This procedure is called mining, after the block is mined by a node, the miner receives a reward for the computational work in form of a transaction fee.
<br>
After the block is verified it is being appended to the current blockchain and the process is therefore finished.

### How are blocks validated?

Blocks are validated through the process known as mining.

The goal of mining is to guess a hash with an exact amount of leading zeros (these are defined by the blockchain, and also decide how difficult a block to mine is).
<br>

In our example the miner needs to find a hash, based on the proof (this means the result of the previous miner) of the previous block. 
<br>

The hash is generated using following formula `new_proof ** 2 - previous_proof ** 2`. This result is then hashed. If the resulting hash starts with 4 leading zeros, the hash counts as valid, and therefore the block is validated and appended to the blockchain.
<br>

It's important to know, that miners are also participants in the blockchain. This means that if there would be no one to mine the blocks, no transactions could be verified and thus not getting into the blockchain. With this in mind miners are a really important part of the blockchain!

In a more prominent blockchain like Ethereum and Bitcoin, the miner receives some respective Cryptocurrency for the mining effort, and also the mining fees which are included in the transaction.