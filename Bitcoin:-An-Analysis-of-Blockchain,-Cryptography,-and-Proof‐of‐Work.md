## Introduction

Imagine a businessman in a tuxedo offering you a Bitcoin for $10 in 2010. You didn’t take it. You’d feel like a fool now, but you didn’t refuse because you weren't smart—you just didn't know what it was. Let's fix that **<mark> by discussing the background and context of why bitcoin was created.</mark>**

## Context of Cryptocurrency

Cryptocurrency was born out of a deep distrust of the traditional financial system, especially after the 2008 global financial crisis. It allows for a decentralized currency that eliminates the need for trusted third party sources such as banks and governments. 

Bitcoin, for example, has no single authority <mark>.The network </mark> is run by thousands of independent computers or nodes all around the world, where each computer has its own identical copy of the public ledger. This public and shared ledger is called the blockchain. Another perk of the shared massive network is its security. This massive, decentralized network is also highly secure; corrupting it would require simultaneously hacking a majority of its computers, an almost impossible feat. **<mark>This security was the primary reason for the rise of bitcoin. Many felt that there needed to be a decentralized currency that users could use for their common currency.  To understand what exactly makes this technology secure we need to dive into understanding the bitcoin blockchain. </mark>**

## Blockchain

The blockchain is essentially a digital ledger or a database that is shared and synchronized across a network of computers. Each block makes up a sort of a page of a ledger book, describing values and transactions based on the digital currency. Each block is chained to the next meaning that the link structure is immutable. 


<img width="288" height="175" alt="image" src="https://github.com/user-attachments/assets/3b2d601d-09d1-4e23-b0f4-3c1465a411b5" />

source: https://crypto.com/en/university/what-is-blockchain-consensus

The only way to change the block on a block chain is to basically change all the blocks after it. This is because every block has a digital seal called a hash, and if anything is changed the hash is changed, and each block uses the hash of the previous seal. **<mark>Hence, this creates a domino effect that would require an attacker to re-calculate every subsequent block—a process known as 'mining'—making fraud computationally exhausting. </mark>**

**<mark> Ultimately, the blockchain is essentially just the technology that allows Bitcoin to be built, storing all the essential information in an immutable chain of hashes. However, for a transaction to be included in that chain, it must be proven legitimate. This is where Cryptography comes in. Just as a block has a hash to secure its place in the blockchain, every separate transaction is hashed and digitally signed to provide ownership. This is where our discussion on cryptography for Bitcoin will begin. </mark>**



<img width="282" height="179" alt="image" src="https://github.com/user-attachments/assets/59defeae-7214-4d26-9f24-8ebdf30e9403" />

source: https://www.athena-alpha.com/mempool/

## Cryptography 


To ensure that the rightful owner can move funds on the ledger, Bitcoin uses a pair of keys: the private key and the public key. The private key is completely private no one should ever be able to have access to it. Our private key allows us to take the hash of our transaction, apply the private key, and when others want to verify it, they use our public key to check that our signature is authentic and mathematically corresponds to the transaction hash. This proves the signature could only have been created by our matching private key. These values are unique and only matched based on the private key and public key pair.

 	**<mark> While cryptography ensures that only the rightful owner can authorize a transaction it doesn’t solve the problem of timing and order. The other main piece of the puzzle for security. In a decentralized system with no central bank to keep track of the clock, the network needs a way to agree on which transactions happened first to prevent users from making multiple valid transactions with the same currency, or also make fake transactions in general. This is where the Proof-of-Work system comes in where the emphasis of security is now created by a massive, collective effort to secure the entire ledger. </mark>**

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/9fdf249a-d41a-4d63-b926-48923096fef0" />

source: https://www.sectigo.com/resource-library/how-digital-signatures-work


## Proof of Work System 

At Bitcoin's core is the Proof-of-Work (PoW) system, a competitive lottery for miners. Miners first bundle new, unconfirmed transactions from the "mempool" into a candidate block. They then assemble a "block header" containing a Merkle Root (a hash of all transactions), the previous block's hash, a timestamp, a nonce (a changeable number), and the current difficulty target.

<img width="300" height="168" alt="image" src="https://github.com/user-attachments/assets/2a31c871-d8ea-469c-a917-f3c725e51250" />

source:https://www.bankrate.com/investing/what-is-bitcoin-mining/

The puzzle to be solved isn’t really a puzzle, it is more of a pure guessing game. The miner runs all the data from the block header through SHA-256 a cryptographic function to produce a hash, and the puzzle is to find a hash that is less than the difficulty target. Where the miner tries millions of nonces per second or more until it finds a hash less than the target value, where there is no predictable or observable pattern at all between the nonce and the hash output.


**<mark>While these cryptographic puzzles and mining systems happen behind the scenes to secure the network, most people don't interact with the blockchain's raw code. Instead, they use user-friendly platforms to buy and sell. To see how these complex theories of decentralization and security play out in the real world, let's take a Deep Dive on a Single Bitcoin Exchange. </mark>**


<img width="313" height="161" alt="image" src="https://github.com/user-attachments/assets/76ed6dbc-d7bb-42f8-a628-6659bdb3740f" />

source: https://cheapsslsecurity.com/p/what-is-the-sha-2-sha256-hashing-algorithm/

## Deep Dive on a Single Bitcoin Exchange

**<mark>Now that we have covered a lot of the fundamental ideas of Bitcoin, let's take a deep dive into what exactly happens when a bitcoin transaction happens to get a better understanding. </mark>** We have two characters Brock Chainey and Professor Shoarinejad and let’s say Brock wants to send a singular bitcoin to Professor. **<mark> Brock opens his wallet</mark>** and uses his private key to create a digital signature, proving ownership and authorizing the transaction. This is broadcast to the network, where nodes validate the signature using Brock's public key and confirm he has sufficient funds.

Valid transactions are added to the memory pool or the “mempool”, the waiting room of all the valid, unconfirmed transactions. From here Bitcoin miners see the transactions in the mempool, and builds up the candidate block where they must win a Proof-Of-Work puzzle allowing them to add it to the blockchain, where the miner that successfully adds it to the blockchain and links it to the prior block receives compensation (in the form of newly created bitcoin, known as the 'block reward,' and all the transaction fees from the block).

When Brock's transaction is included in a block, it has one confirmation. Each subsequent block adds another confirmation. After six confirmations (which takes roughly 60 minutes), the transaction is considered computationally irreversible. The public ledger is now updated, and Professor officially has the Bitcoin. **<mark> This idea of the six confirmations is a practical application that makes up Bitcoin’s idea of ‘The Longest Chain Rule’: the core of bitcoin’s security where the network always trusts the version of history that has the most computation work behind it. </mark>**

 Let’s now say that Brock is a bad actor and wants to trick the Professor into thinking he received his bitcoin on the network. To make this happen Brock will broadcast a real transaction of sending the bitcoin to the professor and the honest network will continue to mine including the valid transformation, and once the blockchain reaches 6 confirmations we know that it is valid. However, at the same time let’s say Brock creates a parallel blockchain without the transaction. 

To succeed, Brock needs over 51% of the network's entire computing power. This would allow his secret chain to eventually grow longer than the honest chain. He could then broadcast his longer chain, and the network would be forced to accept it as the new truth, erasing the original transaction.

However, when we think about this for this to happen Brock would need 51% of all the computing power, called the 51% attack. But this would cost billions of dollars of compute and millions of dollars of energy, completely infeasible. Additionally, if this attack is successful, bitcoin would lose all value and so would that hacker so there would be no incentive either. 

## References

https://www.blockpit.io/en-us/blog/how-does-bitcoin-work#:~:text=Creation%20of%20Digital%20Signatures%3A%20When,the%20owner%20who%20sent%20it.

https://www.coinbase.com/learn/crypto-glossary/what-is-a-51-percent-attack-and-what-are-the-risks

https://www.pluralsight.com/resources/blog/guides/the-cryptography-of-bitcoin

https://www.coinbase.com/learn/crypto-basics/what-is-proof-of-work-or-proof-of-stake

](https://docs.google.com/document/d/1AmNhEixmXHkaX-Z7bKEGXzXAl6F_YISY5u2AWMnnWEc/edit?usp=sharing)