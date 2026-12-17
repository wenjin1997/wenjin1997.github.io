---
title: 关于
---

Hi，我是 Jade 👋

一名喜欢数学、密码学和各种可可爱爱事物的 Researcher。

主要关注零知识证明（ZKP）、密码学和区块链技术，喜欢研究协议背后的数学原理，也享受将理论转化为代码的过程。

这里记录我的学习笔记、技术探索和一些有趣的想法。

编程之外，喜欢宝可梦 ⚡、手帐 📓 和乐高 🧱 。

> Keep Learning and Thinking!

## Research

### [MLE-PCS](https://github.com/sec-bit/mle-pcs)

在安比实验室（SECBIT Labs）期间，我参与了由以太坊基金会（Ethereum Foundation）资助的 MLE-PCS 项目，研究不同的多线性多项式承诺方案，比较它们的设计、安全性与效率。

那段时间，我花了不少精力去理解 FRI 的安全性证明。沿着这条线索，我又读了不少关于编码理论和多项式承诺的论文，慢慢看清了不同协议之间的联系。

📚 下面是我在这个过程中写下的一些笔记。

#### FRI & Proximity Testing

- [Proximity Gaps 与 Correlated Agreement：FRI 安全性证明的核心](https://secbit.io/mle-pcs/fri/fri-proximity-gap.zh.pdf)
- [[BBHR18] FRI 论文 Soundness 解析](https://secbit.io/mle-pcs/fri/BBHR18-FRI.zh.pdf)
- [[BCIKS20] Proximity Gaps 论文 Soundness 解析](https://secbit.io/mle-pcs/fri/BCIKS20-proximity-gaps.zh.pdf)
- [STIR：提升码率来降低查询复杂度](https://secbit.io/mle-pcs/fri/stir.zh.pdf)

#### BaseFold

- [BaseFold 笔记：Random Foldable Codes](https://secbit.io/mle-pcs/basefold/basefold-04.zh.pdf)
- [BaseFold 笔记：IOPP 可靠性分析](https://secbit.io/mle-pcs/basefold/basefold-05.zh.pdf)
- [BaseFold 在 List Decoding 下的 Soundness 证明概览](https://secbit.io/mle-pcs/basefold/basefold-habock-overview.zh.pdf)
- [BaseFold 在 List Decoding 下的 Soundness 证明](https://secbit.io/mle-pcs/basefold/basefold-habock-soundness.zh.pdf)

#### DeepFold & WHIR

- [DeepFold 笔记：协议概览](https://secbit.io/mle-pcs/fri/deepfold.zh.pdf)
- [WHIR: Reed-Solomon Proximity Testing with Super-Fast Verification](https://secbit.io/mle-pcs/fri/whir.zh.pdf)

#### Multilinear PCS

- [Gemini：对接 FRI](https://github.com/sec-bit/mle-pcs/blob/main/gemini/gemini-fri.zh.md)
- [Zeromorph-PCS：对接 FRI](https://github.com/sec-bit/mle-pcs/blob/main/zeromorph/zeromorph-fri.zh.md)
- [缺失的协议 PH23-PCS（四）](https://github.com/sec-bit/mle-pcs/blob/main/ph23/ph23-pcs-fri-01.zh.md)
- [缺失的协议 PH23-PCS（五）](https://github.com/sec-bit/mle-pcs/blob/main/ph23/ph23-pcs-fri-02.zh.md)

## Projects

我也喜欢把零知识证明用到游戏里。🎮

### [Dark Factory](https://ethglobal.com/showcase/dark-factory-zkp-3wizh)

在 ETHGlobal Bangkok 2024 黑客松期间，我们开发了一款融合 Dark Forest 战略探索与 Factorio 资源管理机制的链上游戏。

玩家可以自由设计和优化自己的岛屿布局，再用零知识证明来说明自己的操作符合游戏规则，又不必公开自己的策略。

我负责用 Circom 设计和实现零知识证明电路。经过优化，电路的约束数量降到了 10 万以内，生成证明只需要几秒钟。

🏆 很幸运，我们的项目从 713 个项目中脱颖而出，成为 **ETHGlobal Bangkok 2024 Finalist**，同时获得了 Polygon、Scroll、Blockscout 和 World 的多个奖项。

### [zkPokerdot](https://github.com/wizicer/zkPokerdot)

如何在没有可信第三方的情况下公平地洗牌？如何证明自己打出的牌确实属于自己，同时又不泄露其他手牌？

我们在开发去中心化扑克游戏 zkPokerdot 时，尝试用零知识证明来解决这两个问题。

我主要负责密码学部分的设计与实现，参考 zkShuffle，使用 Circom 编写相关电路，并将 Baby Jubjub 曲线替换为 Jubjub 曲线，以适配 BLS12-381 生态。

🥈 我们拿到了 **Polkadot Hackathon 二等奖**。

## 📬 Find Me

- 🐙 [GitHub](https://github.com/wenjin1997)
- 🐦 [X / Twitter](https://twitter.com/ChinnellHeish)
- 📧 [Email](mailto:wenjinsmail@163.com)

欢迎交流数学、密码学、零知识证明，以及其他有趣的事情。
