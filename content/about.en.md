---
title: About
---

Hi, I’m Jade 👋

I’m a researcher who loves math, cryptography, and all things cute.

My work focuses on zero-knowledge proofs (ZKPs), cryptography, and blockchain technology. I love digging into the math behind protocols and turning those ideas into code.

This blog is where I share my study notes, technical experiments, and ideas that catch my interest.

Away from the keyboard, I’m into Pokémon ⚡, journaling 📓, and building with LEGO 🧱.

> Keep Learning and Thinking!

## Research

### [MLE-PCS](https://github.com/sec-bit/mle-pcs)

At SECBIT Labs, I worked on MLE-PCS, a research project funded by the Ethereum Foundation. I studied how different multilinear polynomial commitment schemes work and compared their designs, security, and efficiency.

I spent a lot of time working through the security proofs for FRI. That led me to papers on coding theory and polynomial commitments, and I gradually began to see how the protocols fit together.

📚 Here are some of the notes I wrote along the way. They’re in Chinese.

#### FRI & Proximity Testing

- [Proximity Gaps and Correlated Agreement at the Heart of FRI’s Security Proof](https://secbit.io/mle-pcs/fri/fri-proximity-gap.pdf)
- [[BBHR18] A Walkthrough of the FRI Soundness Proof](https://secbit.io/mle-pcs/fri/BBHR18-FRI.pdf)
- [[BCIKS20] A Walkthrough of the Soundness Proof in the Proximity Gaps Paper](https://secbit.io/mle-pcs/fri/BCIKS20-proximity-gaps.pdf)
- [How STIR Reduces Query Complexity by Increasing the Code Rate](https://secbit.io/mle-pcs/fri/stir.pdf)

#### BaseFold

- [BaseFold Notes on Random Foldable Codes](https://secbit.io/mle-pcs/basefold/basefold-04.pdf)
- [Analyzing the Soundness of BaseFold’s IOPP](https://secbit.io/mle-pcs/basefold/basefold-05.pdf)
- [An Overview of BaseFold’s Soundness Proof in the List-Decoding Regime](https://secbit.io/mle-pcs/basefold/basefold-habock-overview.pdf)
- [BaseFold’s Soundness Proof in the List-Decoding Regime](https://secbit.io/mle-pcs/basefold/basefold-habock-soundness.pdf)

#### DeepFold & WHIR

- [DeepFold Protocol Overview](https://secbit.io/mle-pcs/fri/deepfold.pdf)
- [WHIR: Reed-Solomon Proximity Testing with Super-Fast Verification](https://secbit.io/mle-pcs/fri/whir.pdf)

#### Multilinear PCS

- [Integrating Gemini with FRI](https://github.com/sec-bit/mle-pcs/blob/main/gemini/gemini-fri.md)
- [Integrating Zeromorph-PCS with FRI](https://github.com/sec-bit/mle-pcs/blob/main/zeromorph/zeromorph-fri.md)
- [The Missing Protocol, PH23-PCS (Part 4)](https://github.com/sec-bit/mle-pcs/blob/main/ph23/ph23-pcs-fri-01.md)
- [The Missing Protocol, PH23-PCS (Part 5)](https://github.com/sec-bit/mle-pcs/blob/main/ph23/ph23-pcs-fri-02.md)

## Projects

I also love finding ways to use zero-knowledge proofs in games. 🎮

### [Dark Factory](https://ethglobal.com/showcase/dark-factory-zkp-3wizh)

At ETHGlobal Bangkok 2024, we built an onchain game that combines the strategic exploration of Dark Forest with the resource management of Factorio.

Players can design and optimize their island layouts, then use zero-knowledge proofs to show that their moves follow the rules without revealing their strategies.

I designed and implemented the circuits in Circom. After optimization, I got the constraint count below 100,000 and proof generation down to just a few seconds.

🏆 Out of 713 projects, Dark Factory was selected as an **ETHGlobal Bangkok 2024 Finalist**. We also won prizes from Polygon, Scroll, Blockscout, and World.

### [zkPokerdot](https://github.com/wizicer/zkPokerdot)

How do you shuffle a deck fairly without a trusted third party? How do you prove that a card you just played was in your hand without revealing the rest of your cards?

We explored both questions using zero-knowledge proofs while building zkPokerdot, a decentralized poker game.

I designed and implemented the cryptographic components. Drawing on zkShuffle, I wrote the circuits in Circom and replaced Baby Jubjub with Jubjub to work with the BLS12-381 ecosystem.

🥈 We won **second place at the Polkadot Hackathon**.

## 📬 Find Me

- 🐙 [GitHub](https://github.com/wenjin1997)
- 🐦 [X / Twitter](https://twitter.com/ChinnellHeish)
- 📧 [Email](mailto:wenjinsmail@163.com)

Feel free to reach out if you’d like to chat about math, cryptography, zero-knowledge proofs, or anything else you find interesting.
