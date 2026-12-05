<p align="center"><img src="github-header.png" alt="Nostra: open-source tools for a post-quantum, proof-of-work blockchain" width="100%"></p>

# Nostra

Nostra is a layer 1, proof-of-work blockchain being built to resist quantum computers. Anyone will be able to mine it. Every payment will need two signatures built on different maths, **ML-DSA-65** and **SLH-DSA-SHA2-128s**, and both must be valid.

Addresses and ids start with `0x`, but Nostra isn't EVM. MetaMask and other Ethereum wallets can't use it, because they can't make post-quantum signatures.

## Where things stand

The testnet comes before anything else. Testnet coins are worth nothing.

| Part | State |
|---|---|
| Blockchain node | Testnet, in progress |
| Wallet, with free test coins | In progress |
| Explorer | In progress |
| Miner | In progress |
| EVM support and a bridge | Planned for later |

Code arrives here with the testnet. Follow along at nostra.sh. The wallet, and everything else that safely can be, will be open source.

## What we say out loud

- Nobody outside the team has checked the code yet. There's no audit.
- With few miners, someone could rent enough computing power to rewrite recent blocks.
- Connections between nodes aren't post-quantum in this version.
- A serious break of SHA-256 would hurt this blockchain, as it would most others.

## Links

- Website: [nostra.sh](https://nostra.sh)
- X: [@NostraPQ](https://x.com/NostraPQ)
- Contact: help@nostra.sh
