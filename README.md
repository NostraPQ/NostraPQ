<p align="center"><img src="github-header.png" alt="Nostra: a post-quantum, proof-of-work blockchain" width="100%"></p>

# Nostra

Nostra is a post-quantum, proof-of-work layer 1 blockchain. Anyone can mine it. Every payment needs two signatures built on different maths, **ML-DSA-65** and **SLH-DSA-SHA2-128s**, and both must be valid.

Addresses and ids start with `0x`, but Nostra isn't EVM. MetaMask and other Ethereum wallets can't use it, because they can't make post-quantum signatures.

## Where things stand

The mainnet is live, and so is the bridge, both ways. Node 1.2.0 is out. The public testnet keeps running for Season 1, with test coins that have no value.

| Part | State |
|---|---|
| Mainnet | Live: [nostra.sh/mainnet](https://nostra.sh/mainnet) |
| Node and miner | Live, version 1.2.0: [releases](https://github.com/NostraPQ/nostra-chain/releases). Mining moves from scrypt to RandomX at mainnet block 17,180 |
| The post-quantum wallet | Live: [wallet.nostra.sh](https://wallet.nostra.sh) |
| Bridge | Live since 18 Dec 2026, both ways: [bridge.nostra.sh](https://bridge.nostra.sh/). 2 $NOSTRA (Robinhood Chain) = 1 NOSTRA (mainnet). Every payout needs 6 of 8 signer keys. Until the 1.2.0 bridge rule opens, the coins for the way in come from a small team account. It opens once 80% of the newest 360 blocks come from 1.2.0 miners, and then the 500 million reserve pays the way in |
| Explorer | Mainnet: [explorer.nostra.sh](https://explorer.nostra.sh). Testnet: [testnet.nostra.sh](https://testnet.nostra.sh) |
| Faucet, free test coins | Live, testnet only: [faucet.nostra.sh](https://faucet.nostra.sh) |

## Code

| Repository | What it is |
|---|---|
| [nostra-chain](https://github.com/NostraPQ/nostra-chain) | The node, the miner and the command-line wallet. Its tests run on every change. |
| [nostra-wallet](https://github.com/NostraPQ/nostra-wallet) | The post-quantum wallet for the web and the desktop. |
| [wallet-watch](https://github.com/NostraPQ/wallet-watch) | Checks every 5 minutes that wallet.nostra.sh is exactly a signed wallet release. |
| [nostra-verifier](https://github.com/NostraPQ/nostra-verifier) | A second implementation of the rules, in Rust, by our own team. It re-checks blocks and both signatures, and compares with the node. |
| [nostra-gpu-miner](https://github.com/NostraPQ/nostra-gpu-miner) | An open-source GPU miner (OpenCL), mining through your own node. |
| [nostra-proof](https://github.com/NostraPQ/nostra-proof) | Flip one bit in either signature and watch the payment get refused. |
| [two-signatures](https://github.com/NostraPQ/two-signatures) | Why every payment carries two post-quantum signatures. |

The bridge's code will be open source here too.

## What we say out loud

- Nobody outside the team has checked the chain's code yet.
- The team runs all 8 bridge signer keys on its own servers for now. Use small amounts.
- The mainnet is young, so someone could rent enough computing power to rewrite recent blocks. Wait for 100 confirmations.
- Links between nodes are encrypted with post-quantum keys when both run version 1.0.0 or later.
- A serious break of SHA-256 would hurt this blockchain, as it would most others.

## Security

Found a security bug? Report it privately, with **Report a vulnerability** on [nostra-chain](https://github.com/NostraPQ/nostra-chain/security) or at help@nostra.sh. Confirmed bugs are rewarded: see the bug bounty at [nostra.sh/bounty](https://nostra.sh/bounty).

## Links

- Website: [nostra.sh](https://nostra.sh)
- Bridge: [bridge.nostra.sh](https://bridge.nostra.sh/)
- Docs: [docs.nostra.sh](https://docs.nostra.sh)
- $NOSTRA and the Nostra coin: [nostra.sh/coin](https://nostra.sh/coin)
- Telegram: [t.me/NostraPQ](https://t.me/NostraPQ)
- X: [@NostraPQ](https://x.com/NostraPQ)
- BitcoinTalk: [the Nostra thread](https://bitcointalk.org/index.php?topic=5602879.0)
- Contact: help@nostra.sh
