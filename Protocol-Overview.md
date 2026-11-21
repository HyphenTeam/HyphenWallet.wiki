# Hyphen protocol and node documentation

Hyphen is a Rust research blockchain for private payments and Wasm applications. On `neural-devnet`, miners evaluate a fixed-point neural network for each nonce. When the BLAKE3 gate passes, they compute the final digest using a 1 MiB scratchpad. Nodes independently verify both thresholds. [Consensus rules](https://github.com/HyphenTeam/HyphenWallet/wiki/Consensus-Neural-Work) · [Block coordinates and recovery](https://github.com/HyphenTeam/HyphenWallet/wiki/HYN3-Identity-and-Recovery)

Hyphen has no live mainnet. Development-network balances have no monetary value. Independent review of the consensus protocol and cryptography is still pending. [Security review](https://github.com/HyphenTeam/HyphenWallet/wiki/Security-Asset-Review)

## Protocol and operations

| Topic | Documentation |
| --- | --- |
| Protocol design | [Whitepaper](https://github.com/HyphenTeam/HyphenWallet/wiki/Whitepaper) · [Neural work](https://github.com/HyphenTeam/HyphenWallet/wiki/Consensus-Neural-Work) |
| Node deployment | [Linux installation](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Deploy-Linux) · [Peer configuration and recovery](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Peer-Network) · [Memory and storage requirements](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Small-Host) |
| Verification | [Build and verification procedures](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Verification) · [Wallet and consensus security review](https://github.com/HyphenTeam/HyphenWallet/wiki/Security-Asset-Review) · [HYN3 algorithm audit and measurements](https://github.com/HyphenTeam/HyphenWallet/wiki/HYN3-Algorithm-Audit) |
| Payments and computation | [Offline payments](https://github.com/HyphenTeam/HyphenWallet/wiki/Offline-Payments) · [AetherCompute settlement](https://github.com/HyphenTeam/HyphenWallet/wiki/Research-Aether-Compute) |
| Protocol research | [Research proposals](https://github.com/HyphenTeam/HyphenWallet/wiki/Research-Four-Core-Innovations) · [Cryptographic requirements for activation](https://github.com/HyphenTeam/HyphenWallet/wiki/Security-Cryptographic-Activation-Gates) |

## Project guides

| Project | Coverage |
| --- | --- |
| [HyphenMiner](https://github.com/HyphenTeam/HyphenMiner/wiki) | Miner identity, reward addresses, CPU mining and GPU acceleration |
| [HyphenPool](https://github.com/HyphenTeam/HyphenPool/wiki) | Settlement modes, payout accounting and recovery after a chain reorganization |
| [HyphenWallet](https://github.com/HyphenTeam/HyphenWallet/wiki) | Wallet recovery, payment confirmation, offline receipts and the payout agent |

## 中文导览

Hyphen 是以 Rust 实现的隐私支付与 Wasm 应用研究链。`neural-devnet` 的矿工搜索由 nonce 派生的定点神经网络输入，初筛通过后执行 BLAKE3 scratchpad，节点独立复算两个门槛。

- [神经共识规范](https://github.com/HyphenTeam/HyphenWallet/wiki/Consensus-Neural-Work)给出区块验证、难度与硬件评估方法。
- **节点运维**　[节点互联与恢复](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Peer-Network-CN)说明如何连接节点并核对同步状态。[构建与验证](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Verification)给出跨项目验证步骤。
- **项目操作指南**　[矿工](https://github.com/HyphenTeam/HyphenMiner/wiki)、[矿池](https://github.com/HyphenTeam/HyphenPool/wiki)和[钱包](https://github.com/HyphenTeam/HyphenWallet/wiki)的文档分别介绍挖矿配置、收益结算和钱包恢复。
