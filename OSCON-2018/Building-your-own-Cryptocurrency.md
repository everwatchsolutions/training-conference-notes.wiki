# Building your own Cryptocurrency

_or why you probably don't need a blockchain_

John Feminella @ Pivotal

http://jxf.me

Recipe for money (fiat currency)

- Trust
- Rules - come from government
- History

All of this is abstracted from users.
  
In a cryptocurrency:

- Trust - comes from math
- Rules - digital protocol
- History - blockchain

Currently, all this isn't abstracted from users...

## let's build a cryptocurrency

### ledger

A record of transactions. Never runs out of room. 
He gave the example of 3 friends who go out a lot and pay for things for each other, swapping money back and forth all the time.  They could just put all their money in a pool and keep track of it in the pool (ledger). 

### Protocol

How we use the ledger. A set of rules. 

### Securing the ledger

You don't want just anyone writing anything they want to the ledger.  Bob paid Andrew $100. Sure, I believe you. 

Use Digital signatures. Need to be able to `sign` and `verify`

You sign a message with a secret key and a unique number (timestamp, Id, etc). 

### distributing the ledger

The problem with distributing is that order matters.  


trust the longest chain

## Should I use a blockchain?

Can you wait for a consensus?
Is this better for me than a database?
Does my app need to be distributed?
Do I need to trust others?