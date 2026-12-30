# Blockchain

Summary of a team report for IT362, July 2025.

**Main idea:** a blockchain is a shared record that many computers keep together, so no single party controls it. Each block holds the hash of the block before it, which makes changes to old records easy to detect.

## How a transaction is recorded

1. The sender signs it with a private key.
2. It is sent to the network and waits with other pending transactions.
3. A miner or validator puts it into a new block.
4. The network agrees on the block.
5. Every node checks the block and adds it to its copy.

## Ways to agree

| Method | How it works | Typical use |
|---|---|---|
| Proof of Work | Computers compete to solve a puzzle | Public networks such as Bitcoin |
| Proof of Stake | Validators are chosen based on the coins they lock up | Public networks |
| PBFT | Known members vote; more than two thirds must agree | Private networks |

## Where it helps, and where it does not

It fits cases where several organisations need one trusted record: payments between countries, supply chains and certificates.

Its limits are speed, scale, energy use (mainly Proof of Work), connecting to older systems, and unclear laws. It also cannot tell whether the data entered was true in the first place.

## Team

Razan Alharbi, Reema Ibrahim Al-Oraini and Wafaa Alluhidan. Supervised by Dr. Shuaa Al-harbi.
