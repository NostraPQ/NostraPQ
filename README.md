<p align="center"><img src="github-header.png" alt="Nostra: open-source tools for a post-quantum, proof-of-work blockchain" width="100%"></p>

# Nostra

Nostra is a post-quantum, proof-of-work layer 1 blockchain. Anyone can mine it. Every payment needs two signatures built on different maths, **ML-DSA-65** and **SLH-DSA-SHA2-128s**, and both must be valid.

Addresses and ids start with `0x`, but Nostra isn't EVM. MetaMask and other Ethereum wallets can't use it, because they can't make post-quantum signatures.

## Where things stand

The public testnet is live, and a public rehearsal of the mainnet is open. Coins on both are test coins with no value.

| Part | State |
|---|---|
| Node and miner | Live on the testnet. The mainnet rehearsal runs the mainnet's rules: [nostra.sh/rehearsal](https://nostra.sh/rehearsal) |
| The post-quantum wallet | Live: [wallet.nostra.sh](https://wallet.nostra.sh) |
| Explorer | Live: [explorer.nostra.sh](https://explorer.nostra.sh) |
| Faucet, free test coins | Live, testnet only: [faucet.nostra.sh](https://faucet.nostra.sh) |
| Mainnet | In the next 24 hours, with the bridge closed. Its code and all its tests: [nostra-chain](https://github.com/NostraPQ/nostra-chain) |
| Bridge from $NOSTRA (Robinhood Chain) | One way. Opens after an outside review of the lock contract and the claim service |

## Code

| Repository | What it is |
|---|---|
| [nostra-chain](https://github.com/NostraPQ/nostra-chain) | The node, the miner and the command-line wallet. Its tests run on every change. |
| [nostra-wallet](https://github.com/NostraPQ/nostra-wallet) | The post-quantum wallet for the web and the desktop. |
| [nostra-proof](https://github.com/NostraPQ/nostra-proof) | Flip one bit in either signature and watch the payment get refused. |
| [two-signatures](https://github.com/NostraPQ/two-signatures) | Why every payment carries two post-quantum signatures. |
| [nostra-verifier](https://github.com/NostraPQ/nostra-verifier) | A second implementation of the rules, in Rust, by our own team. It re-checks every block and both signatures, and compares with the node. |

## What we say out loud

- Nobody outside the team has checked the code yet. There's no audit.
- The mainnet starts with few miners, so someone could rent enough computing power to rewrite recent blocks. Wait for 100 confirmations.
- Links between nodes are encrypted from version 1.0.0, the mainnet's. Links to older testnet nodes are not.
- A serious break of SHA-256 would hurt this blockchain, as it would most others.

## Security

Found a security bug? Report it privately, with **Report a vulnerability** on [nostra-chain](https://github.com/NostraPQ/nostra-chain/security) or at help@nostra.sh. Confirmed bugs are rewarded: see the bug bounty at [nostra.sh/bounty](https://nostra.sh/bounty).

## Links

- Website: [nostra.sh](https://nostra.sh)
- Docs: [docs.nostra.sh](https://docs.nostra.sh)
- $NOSTRA and the Nostra coin: [nostra.sh/coin](https://nostra.sh/coin)
- X: [@NostraPQ](https://x.com/NostraPQ)
- Contact: help@nostra.sh
