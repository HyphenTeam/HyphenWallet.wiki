# Hyphen protocol and node documentation

Hyphen is a research blockchain for private payments. Its standard development network uses Cunningham prime chains as proof of work. A branch may claim each qualifying starting value once. Separate development networks support neural proof of work, contract execution, compute settlement and conditional offline payments. The consensus specification defines the rules for each network. [Consensus profiles](https://github.com/HyphenTeam/HyphenWallet/wiki/Consensus-Profiles)

Hyphen has no live mainnet. Development-network balances have no monetary value. Independent review of the consensus protocol and cryptography is still pending. [Security review](https://github.com/HyphenTeam/HyphenWallet/wiki/Security-Asset-Review)

## Protocol and operations

| Topic | Documentation |
| --- | --- |
| Protocol design | [Whitepaper](https://github.com/HyphenTeam/HyphenWallet/wiki/Whitepaper) · [Consensus profiles](https://github.com/HyphenTeam/HyphenWallet/wiki/Consensus-Profiles) · [Witness inventory and fork weight](https://github.com/HyphenTeam/HyphenWallet/wiki/Witness-Inventory-Measurements) |
| Node deployment | [Linux installation](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Deploy-Linux) · [Peer configuration and recovery](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Peer-Network) · [Memory and storage requirements](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Small-Host) |
| Verification | [Build and verification procedures](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Verification) · [Wallet and consensus security review](https://github.com/HyphenTeam/HyphenWallet/wiki/Security-Asset-Review) |
| Payments and computation | [Offline payments](https://github.com/HyphenTeam/HyphenWallet/wiki/Offline-Payments) · [AetherCompute settlement](https://github.com/HyphenTeam/HyphenWallet/wiki/Research-Aether-Compute) |
| Protocol research | [Research proposals](https://github.com/HyphenTeam/HyphenWallet/wiki/Research-Four-Core-Innovations) · [Cryptographic requirements for activation](https://github.com/HyphenTeam/HyphenWallet/wiki/Security-Cryptographic-Activation-Gates) |

## Project guides

| Project | Coverage |
| --- | --- |
| [HyphenMiner](https://github.com/HyphenTeam/HyphenMiner/wiki) | Miner identity, reward addresses, CPU mining and GPU acceleration |
| [HyphenPool](https://github.com/HyphenTeam/HyphenPool/wiki) | Settlement modes, payout accounting and recovery after a chain reorganization |
| [HyphenWallet](https://github.com/HyphenTeam/HyphenWallet/wiki) | Wallet recovery, payment confirmation, offline receipts and the payout agent |

## 中文导览

Hyphen 是面向隐私支付的研究型区块链。标准开发网采用坎宁安素数链作为工作量证明，每个符合条件的起点在同一分支上只能认领一次。神经工作量证明、合约执行、计算任务结算和有条件离线支付各有对应的开发网。主网尚未上线，开发网余额不具备货币价值。协议与密码学实现仍有待独立审计。

- **协议与共识**　[白皮书](https://github.com/HyphenTeam/HyphenWallet/wiki/Whitepaper)介绍协议设计，[共识规范](https://github.com/HyphenTeam/HyphenWallet/wiki/Consensus-Profiles)列出各网络的验证规则，[见证库存与分叉权重](https://github.com/HyphenTeam/HyphenWallet/wiki/Witness-Inventory-Measurements)说明已有见证如何影响分支权重。
- **节点运维**　[节点互联与恢复](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Peer-Network-CN)说明如何连接节点并核对同步状态。[构建与验证](https://github.com/HyphenTeam/HyphenWallet/wiki/Operations-Verification)给出跨项目验证步骤。
- **项目操作指南**　[矿工](https://github.com/HyphenTeam/HyphenMiner/wiki)、[矿池](https://github.com/HyphenTeam/HyphenPool/wiki)和[钱包](https://github.com/HyphenTeam/HyphenWallet/wiki)的文档分别介绍挖矿配置、收益结算和钱包恢复。
