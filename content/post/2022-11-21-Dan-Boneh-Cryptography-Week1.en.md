---
layout:     post
title: "Dan Boneh’s Cryptography I, Week 1"
description: "Notes from the first week of Dan Boneh’s Cryptography I course."
date:       2022-11-21
author: "Jade Xie"
cover: "/img/2022-11-21-Dan-Boneh-Cryptography-Week1/background.jpg"
published: 2022-11-21
tags:
    - ZKP
    - Notes
    - Dan Boneh Cryptography I

categories: [ ZKP ]
URL: "2022/11/21/Dan-Boneh-Cryptography-Week1/"
---

I started learning cryptography with Dan Boneh’s [Online Cryptography Course](https://crypto.stanford.edu/~dabo/courses/OnlineCrypto/). The companion book is [A Graduate Course in Applied Cryptography](http://toc.cryptobook.us/). You can also take [Cryptography I on Coursera](https://www.coursera.org/learn/crypto).

Here are my notes from week one.

## **Course Overview**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%201.png)

cryptography everywhere, DVDs are encrypted by CSS and Blu-rays by AACS encryption.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%202.png)

The common HTTPS bottom is SSL/TLS. There is no eavesdropping or tampering in the secure communication.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%203.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%204.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%205.png)

The symmetric encryption system uses the same key. Encryption algorithms are public and never use a proprietary encryption algorithm.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%206.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%207.png)

cryptography is not a solution to all security problems, such as software loopholes or engineering attacks.

## **What is cryptography?**

### Crypto core

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%208.png)

The core of cryptography establishes a key to ensure the reliability and integrity of communication.

### But crypto can do much more

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%209.png)

cryptography can be applied in anonymous exchanges, where anonymity is mutual, where Alice does not know who the other party is and Bob does not know who it is.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2010.png)

cryptography is applied to anonymous electronic money, similar to when we go to the store to consume it, not to let the store know who we are, and in the network, to ensure that electronic money does not duplicate consumption.

### **Protocols**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2011.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2012.png)

In the case of elections or private auctions, there is a trusted third party to publish the results. There is an important theory here that anything that can be done by a trusted third party can be done without a third party.

### **Crypto magic**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2013.png)

### **A rigorous science**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2014.png)

cryptography is a strict discipline that follows the above three Steps.

## **History**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2015.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2016.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2017.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2018.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2019.png)

Replaced encryption has a large key space, with a full order of 26 letters.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2020.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2021.png)

The method of decrypting replacement encryption is to use the frequency with which the letters e appear most frequently, so that we can measure the frequency with which they are intercepted, and the letter with the highest frequency corresponds to the letter e. Then we use the frequency with the two letters.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2022.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2023.png)

When we know the length of the encryption letters in the key, it's pretty good to crack.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2024.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2025.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2026.png)

## **Discrete Probability**

See [https://en.wikibooks.org/wiki/High_School_Mathematics_Extensions/Discrete_Probability](https://en.wikibooks.org/wiki/High_School_Mathematics_Extensions/Discrete_Probability) for a detailed description of this section.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2027.png)

### Events

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2028.png)

### The union bound

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2029.png)

### Random Variables

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2030.png)

### The uniform random variable

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2031.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2032.png)

### Randomized algorithms

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2033.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2034.png)

### Independence

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2035.png)

### XOR

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2036.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2037.png)

An important inference is that Y is a random variable, X is an independent evenly distributed variable, and Y is an evenly distributed variable or later.

### **The birthday paradox**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2038.png)

When $n=1.2 \times \sqrt{|U|}$, the probability of having two variables equal to or equal to $1/2$ is greater in $U$. Common sense suggests that it may be $|U|/2$ and is therefore called a paradox.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2039.png)

## The One Time Pad

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2040.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2041.png)

Key is as long as the message you want to encrypt.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2042.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2043.png)

Key can also count it out, it's m and c or something.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2044.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2045.png)

What is a secure encryption? Shannon's definition is that you can't get any information from a secret text about the original language.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2046.png)

Using probability to define a personal security, i.e. it is impossible to distinguish between any two originals from a secret text, and the probability of obtaining two different versions of the message is the same.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2047.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2048.png)

OTP is perfect security.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2049.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2050.png)

OTP was no secret attack, but there were other attacks.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2051.png)

## **Pseudorandom Generators**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2052.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2053.png)

I'll replace the random key with the pseudo-random key.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2054.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2055.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2056.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2057.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2058.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2059.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2060.png)

Never use the `random()` function in glibc in encryption.

## **Negligible vs. non-negligible**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2061.png)

Neglectable: It means faster than multiple reverse declines.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2062.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2063.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2064.png)

## **Attacks on OTP and stream ciphers**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2065.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2066.png)

The same PRG(k) cannot be used twice.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2067.png)

Client-to-service and client-to-client should use a different key.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2068.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2069.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2070.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2071.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2072.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2073.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2074.png)

You can add p in the middle and then tamper with it.

## **Real-world Stream Ciphers**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2075.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2076.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2077.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2078.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2079.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2080.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2081.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2082.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2083.png)

## **PRG Security Defs**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2084.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2085.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2086.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2087.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2088.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2089.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2090.png)

A safe PRG is unpredictable.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2091.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2092.png)

In turn, it is established that an unpredictable PRG is safe.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2093.png)

Using the counter-problem of the previous Yao'82. Unsafe PRG is predictable.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2094.png)

More generally, generally insistinguishable.

## Semantic security

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2095.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2096.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2097.png)

The first two definitions are too strong and require a weaker definition to find existing $m_0$ and $m_1$.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2098.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%2099.png)

Here is the definition of a technically safe.

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20100.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20101.png)

OTP is technically secure.

## **Stream ciphers are semantically secure**

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20102.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20103.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20104.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20105.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20106.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20107.png)

![Untitled](/img/2022-11-21-Dan-Boneh-Cryptography-Week1/Untitled%20108.png)
