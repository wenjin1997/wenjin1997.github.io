---
layout:     post
title: "How to Explain Zero-Knowledge Protocols to Your Children"
description: "How the story of Ali Baba and the thieves illustrates zero knowledge."
date:       2022-11-28
author: "Jade Xie"
cover: "/img/2022-11-28-How-to-explain-zero-knowledge-protocols-to-your-children/background.jpg"
published: 2022-11-28
tags:
    - ZKP
    - Notes

categories: [ ZKP ]
URL: "2022/11/28/How-to-explain-zero-knowledge-protocols-to-your-children/"
---

**[How to Explain Zero-Knowledge Protocols to Your Children](http://pages.cs.wisc.edu/~mkowalcz/628.pdf)** introduces zero knowledge through the story of Ali Baba and a mysterious cave. There’s also a [Chinese translation](https://blog.dreamerryao.wiki/archives/%E8%AF%91howtoexplainzero-knowledgeprotocolstoyourchildren). Here are my notes.

## The Strange Cave of Ali Baba

Every day at the market, thieves stole from Ali Baba and ran into a cave. The path split in two, and he could only follow one branch. Somehow, the thieves always escaped. After forty thefts, Ali Baba was suspicious. The odds of guessing right forty times in a row were just $\frac{1}{2^{40}}$. The cave had to be hiding something!

![Untitled](/img/2022-11-28-How-to-explain-zero-knowledge-protocols-to-your-children/Untitled.png)

One day, Ali Baba hid inside the cave. He heard a thief say “Open Sesame!” and saw a passage open between the two branches.

![Untitled](/img/2022-11-28-How-to-explain-zero-knowledge-protocols-to-your-children/Untitled%201.png)

That explained the escapes. After some experimenting, Ali Baba found he could change the magic words. Now he alone knew the new secret. He wrote down the story in a manuscript and passed it on.

## The Fate of the Manuscript

Generations later, his descendant Mick Ali wanted to convince people he knew the magic words without revealing them. A TV crew filmed the experiment.

1. The camera crew films both dead ends in detail.
2. Everyone leaves. Mick enters alone.
3. A reporter walks to the fork, flips a silver coin, and calls out which branch Mick should emerge from.
4. They repeat the experiment forty times.

Forty successes in a row make a convincing case that Mick knows the magic words.

## The Jealous Reporter

A jealous reporter hires a lookalike who has no idea what the words are. He repeats the experiment and edits out every failure, leaving forty consecutive successes on film.

Viewers can’t tell the edited footage from the genuine recording. That’s the intuition behind **zero knowledge**. The live challenges can convince the reporter, yet the recording reveals no secret.

## The Tests in Parallel

Could we run the forty rounds in parallel? Imagine a building with a cave on every floor, each with its own password and actor. Everyone enters at once, receives a random challenge, and comes out. There’s a trade-off between the number of secrets and the number of scenes to film.

## The Prior Agreement

Can we simulate forty consecutive successes without editing? Yes. The verifier and prover could agree in advance which side the verifier will call out each time.

## A Single Test, A Single Secret

Can a single test convince us just as strongly? Imagine a cave like the one below.

![Untitled](/img/2022-11-28-How-to-explain-zero-knowledge-protocols-to-your-children/Untitled%202.png)

In this cave, one test gives us the same confidence in Mick’s knowledge as forty rounds in the original cave.
