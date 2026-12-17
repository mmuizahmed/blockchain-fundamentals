# Blockchain Fundamentals

Study notes from the Bitcoin whitepaper and Patrick Collins Blockchain Basics lesson.

## Main Points

- Blockchain is a chain of blocks. Every block has data and the hash of the previous block.
- Hash is a fixed size fingerprint of data. Small change in data gives a completely different hash.
- Genesis block is the first block. It has no previous block.
- Changing old data changes its hash, so the next block link breaks. This makes history tamper-evident.
- Double spending means using the same coin two times. Blockchain stops it by keeping one public record of transactions.
- Digital signature proves the owner sent the transaction. Private key signs, public key verifies.
- Proof of Work: miners solve a hard puzzle to add a block. Changing history means redoing all that work.
- Proof of Stake: validators lock coins to add blocks. Wrong work can lose their locked coins.
- Consensus is how all nodes agree on the same chain without one central server.
- Merkle tree joins many transaction hashes into one root hash, so one transaction can be verified fast.
- More confirmations means more blocks on top, so a transaction becomes harder to reverse.

## What I Understood

A blockchain does not need a bank or server in the middle. Hashes lock the old record, and consensus decides the next block, so everyone can check the same history.
