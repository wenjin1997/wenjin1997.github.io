---
layout:     post
title: "An Introduction to Zero-Knowledge Proofs from SECBIT Labs"
description: "Reading notes on SECBIT Labs’ series about proofs, simulation, and knowledge extraction."
date:       2022-11-30
author: "Jade Xie"
cover: "/img/2022-11-30-sec-bit-zkp-summary/toni-osmundson-ZQtk_VAvO7Y-unsplash.jpeg"
published: 2022-11-30
tags:
    - ZKP
    - Notes

categories: [ ZKP ]
URL: "2022/11/30/sec-bit-zkp-summary/"
---

Here are my notes on four articles from SECBIT Labs’ introduction to zero-knowledge proofs.
- [A First Look at Zero Knowledge and Proofs](https://secbit.io/blog/2019/07/31/zero-knowledge-and-proof/)
- [Understanding Zero Knowledge Through Simulation, Parallel Universes, and Time Travel](https://secbit.io/blog/2019/08/06/understand-zero-knowledge-proof-by-simulator/)
- [Mind Reading and Knowledge Extraction in Zero-Knowledge Proofs](https://secbit.io/blog/2019/08/28/extractor-and-proof-of-knowledge/)
- [King Arthur's Random Challenge: From Interactive to Non-Interactive Zero-Knowledge Proofs](https://secbit.io/blog/2019/11/01/from-interactive-zkp-to-non-interactive-zkp/)

## A First Look at Zero Knowledge and Proofs
Source: [A First Look at Zero Knowledge and Proofs](https://www.notion.so/08ecfbfe0c254900b8da3a81ab8001b8#5df9c0fd1da0455099a234b83f0af128).

The article begins with a history of “proof”.
* ancient Greece, "prove" = "Insight."
* Early in the 20th century, "Prove" = "Symbol reasoning"
* The '60s, 'proof' = 'Procedure'
* In the 1980s, "prove" = "interactive" broadened the concept of "prove" by constructing two Turing machines to "interact" rather than "debate" to prove whether a proposition is probabilities.

**What's the zero-knowledge proof for?**

> zero-knowledge proof Technology solves the problem of trust in data, in computing!

> zero-knowledge proof technology can "simulate" a third party to ensure that a particular assertion is credible.

In other words, when we get a classified data, and then there's a zero-knowledge proof. This zero-knowledge proof is saying "X claims about data," and then it's worth an angel whispering in our ears saying, "X claims about the data!"

This X assertion can be very flexible, and it can be an algorithm for NP complexity. The big white word says that if we can write a program (an algorithm of multiple times) to determine whether a data meets an X claim, then it can be used. zero-knowledge proof It's a way to express it. It's common sense to say that as long as the data is objective, then... zero-knowledge proof It is.

Use of zero-knowledge proof:
* Data privacy protection
* Compute compression and block chain expansion
* Message encryption from end to end
* Identification
* To centralize storage.
* Credit records
* Trade agreements for the construction of fully equitable and realistic digital goods


**Distinction between knowledge and information:**
1. "Knowledge" is related to "computing difficulty," and "information" is not.
2. "Knowledge" has to do with what is known to the public, and "information" has to do mainly with what is known.

**Validation of computing and circuit satisfaction issues:**

The other problem is the NP-Complete problem. The NP-Complete problem is one of a kind of problem. His solution is difficult to complete in multiple times, i.e., "suggesting difficulties," but the validation process can be completed in multiple times, that is, "simplistic authentication".

> So-called circuit gratification means that there is a solution that meets the circuit. If the output value of this decomposition is equal to a defined value, then the decomposition can be `meaning' the circuit calculation process.

> "zero knowledge Consistency Certificate Agreement" provides the most direct protection technology for privacy/sensitive data

## Understanding Zero Knowledge Through Simulation, Parallel Universes, and Time Travel
Source: [Understanding Zero Knowledge Through Simulation, Parallel Universes, and Time Travel](https://secbit.io/blog/2019/08/06/understand-zero-knowledge-proof-by-simulator/).

**Definition of security and non-discrimination**

This part is knowledge in cryptography.

Everything is safe. Only after mathematical proof can you be convinced that the security of this algorithm/program is based on very clear "security assumptions."

> Perfect safety: If you're an attacker, you can't get any valuable information through secret texts, the only way to crack it is by blindfolding.

 In the book "A Graduate Course in Applied Cryptography" by Dan Boneh and Victor Shoup, it is defined as:

![](/img/2022-11-30-sec-bit-zkp-summary/perfect%20security.png)

The lack of access to information in secret means that you do not have any additional computational capability that can help you to calculate it in a shorter time.

> Semantic security: Assuming you are an attacker, you can't calculate any valuable information over time in secret.

The book defines it as:
![](/img/2022-11-30-sec-bit-zkp-summary/semantic%20security.png)

Indistinguishable concepts:
And we introduced the concept of "non-discrimination" to re-state the security of encryption algorithms: assuming you're an attacker, I have an encryption algorithm:

1. You've produced two randomly long lines of instruction, `m1` = "Down in the day, the Yellow River into the water," `m2` = "Burn, hot, hot."
2. You give me these two paragraphs, `m1` and `m2`.
3. I randomly choose an express not to tell you which one, and then encrypt it to create a secret `c`.
4. I'll show you the secret `c` and let you know if this `c` is made of Tangse encryption, or is it coded?
5. If you can't crack `c` with a computer for multiple times, which means you can't tell the source of `c`, then it means that encryption algorithms are semantically secure.

**Distinguishing between two worlds**

Proven zero knowledge process, equal to the construction of a "simulation" algorithm that allows the simulator to simulate an "unknowledged" ideal world. If the algorithm exists, and the two worlds are indistinguishable, it will prove.

The so-called non-discrimination is directed at individual perceptions in the ideal world, and the so-called "differentiability" is directed at the gods outside the world.

First of all, "zero knowledge" is to protect Alice's interests, because Alice does not want to reveal more information to Bob during the interaction, does not want Bob to know her secrets,w or even want Bob to analyze even a little bit of information from the interaction. How can we guarantee this? When the simulator is here, it can simulate a world of vision that is exactly the same as the real world, and then the simulator can easily deceive any opponent in this world, leaving each other unable to tell whether they are in the real world or the ideal world. Because the simulator doesn't have that secret w, Ideal World is zero knowledge. And because of the indistinguishability of the two worlds, we can conclude that Alice's interactive agreement is "zero knowledge".

**Map 3 dye problem zero-knowledge proof**

The zero-knowledge proof process is illustrated in the article by the image of the picture. But this is for honest Bob, and if it's not honest Bob? If Bob chooses a different side after the simulator's first runback, then the simulator can run it back after the colours are broken, and after multiple runbacks of time, Bob's great probability always chooses the edge of the simulator for dyeing, and then the simulator comes to the third step and turns on the paper.

**Ali Baba, Cave and Sesame open.**

The story of Ali Baba and the Bandits is again presented in the article, which is derived from the paper [How to explain zero-knowledge protocols to your children](http://pages.cs.wisc.edu/~mkowalcz/628.pdf), the notes of my paper [Here.](https://wenjin1997.github.io/2022/11/28/How-to-explain-zero-knowledge-protocols-to-your-children/). The Jealous Reporter's cutting method is the superpower of the simulator, which is confirmed by the fact that the two television stations have undistinguishable videos, and that the one who doesn't know the secret of the cave is zero knowledge.

**the simulator and Turing**

the simulator can't just hang on. the simulator is actually just a Turing machine, and the time reverses mentioned above are functions that can be performed by the Turing machine.

This is an important part of the article.

The process of proving zero knowledge is to find an algorithm, or, more generally, to write a code that operates in an external computer system, but achieves the functionality of a virtual machine. And in a virtual machine, there is a Zlice that does not have "knowledge" as input, and that can be used to fool Bob into a virtual machine.

## Mind Reading and Knowledge Extraction in Zero-Knowledge Proofs
This article is actually explaining the soundness of zero-knowledge proof.

**"zero knowledge" vs. "Soundness."**
zero-knowledge proof is not defined by an **List of events not permitted**, but by giving the most extreme "simulation condition".

The term "simulation conditions" refers to the realization of an "ideal world" through a "simulation" method that makes it indistinguishable from the "real world" and, because knowledge does not exist in the ideal world, leads to the conclusion that the real world meets "zero knowledge".

We continue to analyze the three characteristics of the next interactive system (security protocol) - "completeness", "soundness" and "zero knowledge".

> Soundness: Alice cannot pass Bob's proof without knowledge.
> 

> Completness: Alice can be validated by Bob if he has knowledge.
> 

> zero knowledge (Zero-knowledge): Alice does not disclose any information about knowledge during the interactive process.
> 

We can see that there is a "symmetry" between "soundness" and "compensation." Soundness guarantees that bad Alice will fail, and completeness guarantees that honest Alice will succeed.

**A simple Schnorr protocol**

This subsection complements the knowledge of the communities.

Alice has a secret number, `a`, which we can imagine as a "private key" and then "map" it to a point `a*G` on an elliptical curve, which is short `aG`. This point we use as a "public key".

- `sk = a`
- `PK = aG`

Please note the word "map," and let's give you a brief overview of the concept of "same." There is a homogenous mapping relationship between the limited area of the elliptical curve. Limited area, we use the symbol `Zq`, where the prime number `q` refers to the size of the limited area and it refers to an integer collection from `0, 1, 2, …, q-1`. And on an elliptical curve, we can create a "recycling group" with a base point, `G`, marked with `0G, G, 2G, …, (q-1)G`, which is exactly the sum of `q` curve points. Any two curve points are perfect for a "special binary" operation, `G + G = 2G`, `2G + 3G = 5G`, which appears to be similar to the "additional" operation, meeting the exchange and integration laws. So we're using this symbol `+` as a symbol. This group is referred to as a circular group because the last element of the group `(q-1)G`, plus an `G`, is rolled back to the first element of the group `0G`.

To give any limited integer `r`, we can find a corresponding point `rG` in the loop group, or multiply the `r*G` by a scale. But it's hard to calculate in turn, it's a "cryptography" problem, which is called a discrete logarithmic problem [2].

That is, if you give any point `R` to an elliptical curve circle, which integer in a limited area corresponds to `R`, this calculation is difficult, and if the limited area is large enough, for example, 256bit, we can only assume that this reverse calculation is impossible.

The Schnorr protocol makes full use of a one-way map between a limited area and a circular group, achieving the simplest zero-knowledge proof security protocol: Alice proved to Bob that she owns the `PK` private key `sk`.

The `z` calculation and validation process is interesting and has several key techniques:

1. First, Bob must give a "random" number of challenges, and then Bob should check `z` on the elliptical curve. If we look at the challenge number `c` as an unknown number, then the `r+a*c=z` can be seen as a one-dollar one-time equation, where `r` and `a` are equation coefficients. Please note that under the unknown circumstances of `c`, if `r + a*x = r' + a'*x` is to be established, then according to Schwatz-Zippel Theorem[3], the high probability `r=r'` and `a=a'` are established. That is, it is almost impossible for Alice to find another pair of different `r'`, `a'` to calculate that the `z` lied to Bob under the unknown conditions of `c`. This random challenge `c` meets `r` and `a` limits. Although Bob randomly selected a number, Alice had to calculate `z` using a private key `a` because Alice had no prior knowledge. Here's the key: `c` must be a random number.
2. Bob validation is done on an elliptical curve. Bob does not know `r`, but he knows that `r` maps points on the curve `R`; and Bob doesn't know `a`, but he knows that the `a` maps points `PK`, or `a*G`. By congener mapping with Schwatz-Zippel theorem, Bob can verify whether `z` is correctly calculated, so that Alice is really `z` calculated by `r` and `a` but does not expose `r` and `a`.
3. Also, the random number `r` generated in the first step of the agreement ensures the confidentiality of the `a`. Because any secret is combined with a random number consistent with the "consistent distribution" and still corresponds to the "consistency distribution".

`c` must be random.

**Back to the Simulator**

Soundness and zero knowledge have a striking symmetry. **Soundness limits what a dishonest Alice can get away with. Zero knowledge limits what a dishonest Bob can learn.** We’ll see that symmetry again when we simulate the ideal world.
