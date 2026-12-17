---
layout:     post
title: "Cryptographic and Physical Zero-Knowledge Proof Systems for Solutions of Sudoku Puzzles"
description: "Reading notes on cryptographic and physical ways to prove that you know a Sudoku solution."
date:       2022-11-29
author: "Jade Xie"
cover: "/img/2022-11-29-Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/background.jpg"
published: 2022-11-29
tags:
    - ZKP
    - Notes

categories: [ ZKP ]
URL: "2022/11/29/Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/"
---
The paper [Cryptographic and Physical Zero-Knowledge Proof Systems for Solutions of Sudoku Puzzles](https://link.springer.com/content/pdf/10.1007/s00224-008-9119-9.pdf) explores both cryptographic and physical approaches to proving that you know a Sudoku solution.

## 1 Introduction

How to convince people that you know an Sudoku solution without revealing it. Focus on two things, the prover how to explain:

1. Gives an Sudoku problem and there's a solution.
2. He knows that, but he doesn't need to give any other information about it.

The Sudoku problem is a NAP problem in calculating complexity, in fact, a NAP-total problem. The NAP problem means that it is easy to verify whether a solution is correct.

## 2 Definitions

The generic Sudoku problem, the Sudoku problem is $n = k^2$, with a total of $n \times n$ grids, each small block is $k \times k$ size, and the number is $\{ 1, ..., n\}$. Like the usual. $k = 3$ ， $9 \times 9$ Size Sudoku 。 A specific example of a problem Sudoku settlement is an $O(n^2 \log n)$-bit settlement.

### Cryptographic Functionalities

There are two parties to the agreement, one for the prover and one for the verifier. Once the prover and the verifier have been fixed, their cross-message messages can be considered as a function containing only random numbers of prover and verifier. Some of the nature of the agreement is discussed below:

1. completeness. 
    
    An honest verifier will have a correct proof. That is, a prover has a legal solution to follow that agreement.
    
2. soundness error. 
    
    > The **soundness error** (or soundness) of the protocol is the (upper bound on the) probability that a verifier accepts an incorrect proof, i.e. a proof to a fallacious statement; in our case this corresponds to the event that a prover who does not a solution to a given Sudoku puzzle, claims that it knows to solve it, and the verifier accepts this claim.
    > 
    
    For proof of error, how much probability would be verified by the verifier.
    
3. zero-knowledge. 
    
    > The goal in designing the protocols is to prevent the verifier from gaining any new knowledge from a correct (interactive) proof. I.e., the protocol should be zero- knowledge in the following sense: whatever a verifier could learn by interacting with the correct prover, the verifier could learn itself.
    > 
    
    What's zero knowledge? Whatever Verifier learns through interaction with prover, then Verifier can learn through interaction with himself, and it's true that nothing else is revealed. There is a valid the simulator in the operation. This the simulator creates a dialogue between the verifier and the prover, while only pizzle, not Sudoku. The distribution between the verifier and the prover dialogue in the simulator and the real situation are required to be the same, so that no distinction can be made between the simulator and the real situation.
    
4. proofs-of-knowledge.
    
    > Our protocols should also be ***proofs-of-knowledge***: if the prover (or anyone imper-
    sonating him) can succeed in making the verifier accept, then there is another ma-
    chine, called the *extractor*, that can communicate with the prover and actually come
    up with the solution itself. This must involve running the prover several times using
    the same randomness (which is not possible under normal circumstances), so as not
    to contradict the zero-knowledge properties.
    > 
    
    Proof that the prover does have knowledge, that it has access to knowledge by interacting with prover, and, of course, that it does not send the usual random numbers, that it can use the same random numbers many times.
    

The only cryptography tool to prove that is used in the paper is a commitment protocol. A commitment agreement that sends the recipient to commit to a value for which the recipient will not learn anything useful. Such a protocol has two phases:

1. **commit phase** Commitment stage.
    
    The sender bound some values $v$ and the recipient could not determine any useful information about $v$. In particular, for any $b$ and $b’$, the recipient could not distinguish between $v=b$ and $v=b’$. This is known as ********* **hiding** ******.
    
2. decommit or reval phase
    
    When the recipient acquires $v$, ensure that it is the original value, that is, once the session phase is over, the recipient will receive a single value in the reval phase. This is called **binding**.
    

Bit commission can be implemented efficiently.

### Physical Protocols

The article uses tamper-event secured envelopes, which is a letter-proof envelope. In the case of Sudoku, each covered card is considered to be a tamper-events sealed envelopes, turning the card open is tantamount to opening the envelope.

## 3. Cryptographic Protocols

Two things must be assured by the verifer:

1. There's a solution.
2. I mean, the charge knows that.

zero knowledge Structures certified by agreement:

> 1. The prover commits to several values. These values are functions of the instance,
The proof and some demonstration know only to the charge.
>  1. The verifier requests that the prover open some of the committed values—this is
   called the *challenge*. The verifier chooses the challenge at random from a collec-
   tion of possible challenges.
>  2. The certificate opens the requested values.
>  3. The verifier checks the consistency of the opened values with the given instance,
   The proofer verifies the consistency of the open value of the given instance and then accepts or rejects it accordingly.
> 

The distribution of values that are required to be opened in Steps 3 is a valid function on Sudoku questions and challenges sent in Steps 2. Combining the indistinguishable nature of the commitment agreement then indicates the existence of valid the simulator.

the simulator The operation is as follows: Steps Possible challenge by random selection of a proof party in 2 to calculate Steps Values that meet the challenge. the simulator Simulates that these values are sent to the certifying party and then runs the proof party's algorithm, using the newly acquired values and Sudoku questions as input. the simulator ♪ Will get in ♪ Steps Challenges sent in 2. If the challenge is the value it guessed before, the simulator opens the commitment sent before, then the certifying party will naturally accept, and the simulator will continue with the agreement, otherwise the simulator will reset and restart. Here's a little bit of a twist. Here's the text:

> The simulator operates in the following way: it picks at random a challenge that the verifier might send in Step 2 (i.e. it guesses what the verifier’s challenge will be), and computes commitments for Step 1 that will satisfy this challenge. The simulator simulates sending these commitments to the verifier, then it runs the verifier’s algo- rithm with the puzzle as its input, a fresh set of random bits and these commitments being the first message it receives. It then obtains the challenge the verifier sends in Step 2. If this challenge is indeed the value it guessed, then the simulator can open the commitments it sent and the verifier should accept; the simulator can continue simulating the protocol and output the transcript of the simulated protocol execution. Otherwise, the simulator resets the simulation and starts it all over again.
> 

If the number of possible challenges is multiple, every the simulator guessing the proof party's challenge is correct by using the “reasonably high” probability. This process ensures that the protocol is zero knowledge, because the output of the simulator is indistinguishable from the output of the certifying party, but the simulator calculation of the process does not interact with the certifying party and no knowledge of the solution is available.

### 3.1 A Protocol Based on Coloring

For 3-Colorability Protocol, the prover reorders the colour, and then submits the colour after each vertex. The certifying party randomly selects a side to check whether the color of the side is different.

For the Sudoku issue, the agreement is as follows:

![Untitled](/img/2022-11-29-Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/Untitled.png)

Prover Steps is randomly selected as an arranged $\sigma$ map from $\{1,\dots,n\}$ to $\{1,\dots,n\}$ to avoid leaking the original solution.

### 3.2 An Efficient Cryptographic Protocol with Constant Soundness Error

The following is a constant list of such protocols. The idea of the protocol is to copy each unit three times, creating a view of the decomposition rows, columns, and sub-grids.

1. Corresponding rows, columns, sub-grids contain all possible numbers, e. g. $\{ 1,2,...,n \}$.
2. The three versions of a unit are of the same value.
3. These copied units contain predefined values.

If all three of the above conditions are met, the existence of such a solution and the prover knows it. The specific agreement is as follows:

![Untitled](/img/2022-11-29-Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/Untitled%201.png)

The above process is not well understood, for example in the case of $n=4$, the number range of the $3 \times n^2 = 2 \times 4^2 = 3 \times 16$ and Sudoku puzzles is $\{ 1,2,3,4 \}$. This is the three unsolved copies of rows, columns and subgrids.

![Untitled](/img/2022-11-29-Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/Untitled%202.png)

Prover：

1. Commit to $3 \times n^2$ values $v_1,v_2,…,v_{3 \times 4^2}$. The entries $v_{i_1}、v_{i_2}、v_{i_3}$ hold three copies of the same value in the solution. The triple $(i_1,i_2,i_3)$ gives their randomized indices. The diagram shows $(3,16,9)$ and $(80,1,17)$.
2. Commit to $n^2$ triples $(i_1,i_2,i_3)$ with indices in $\{ 1,2, \dots , 3 \times n^2 \}$. One example is $\{ (3,16,9),(80,1,17)\dots,(i_1,i_2,i_3), \dots \}$.
3. Submit Steps Name of each of the two three-dollar groups, if $(3,16,9)$ The name. $(rows,columns,subgrids)$ ， $(80,1,17)$ And in response, $(subgrids,rows,columns)$ 。
4. Submit Steps 1 in $3n$ group position, corresponding to rows, columns and sub-grids, and there are no two cells in each group that intersect. For example, the blue arrow part of the chart.

Verifier: Select one of the following three to challenge:

(a) Open Steps 1 in $3 \times n^2$ value, and Steps 4 in. $3n$. Verify whether each group contains $n$ Different values, no interlocking of any two groups.

Open Steps 1 in $3n^2$ value and Steps 2. Validate the submission of the same values for the sub-script.

(c) Open Steps values submitted in 2, 3 and 4 and Steps It's filled out in one. Sudoku, for example, the purple number in the diagram. Verify that (i) the open value is the same as that previously set, and (ii) Steps Each of the four pools is consistent with the previous position, and (ii) the names of each tri-dimensional group are correct.

### Overhead of our Protocols

Both of the above agreements can be reduced by double implementation.

## 4 Physical Protocols

Physical protocols, using Tamper Evidence as the physical basis for cryptography, are sealed envelopes.

A further difference between an cryptography agreement and a physical agreement is that:

> The protocol does not prevent cheating by adversaries that accept the risk of being labelled as cheaters (in this respect it is similar to the model of covert adversaries).
> 

Two functions need to be used: shuffle and triplicate.

There are three ways to achieve sealing:

1. Sealed Envelope
2. Shaving cards.
3. The certifying party and the certifying party are in the same room, using a standard non-transparent card, sealed to cover the numbers, and the unmasking of the numbers is the flipping of the cards and moving them up.

Agreement 3

> **Protocol 3**  *A physical protocol with* 1/9 *soundness error*
> 
> - *The prover places three scratch-off cards on each cell*. *On filled-in cells*, *he places
> three cards with the correct value*, *which are already open* (*scratched*).
> - *For each row/column/subgrid*, *the verifier chooses* (*at random*) *one of the three
> cards of each cell in the corresponding row/column/subgrid*.
> - *The prover makes packets of the verifier’s requested cards* (*i*.*e*. *for every row/
> column/subgrid*, *he assembles the requested cards*). *He then shuffles each of the* 3n
> *packets separately* (*using the shuffle functionality*), *and hands the shuffled packets
> to the verifier*.
> - *The verifier scratches off all the cards in each packet and verifies that each packet
> contains all of the numbers*.

This protocol has a relatively high number of shuffles to implement, and in the case of $9 \times 9$, $3 \times n = 3 \times 9 = 27$ shuffles are required, which is too many in practice.

### 4.1.1 Reducing the Number of Shuffles

![Untitled](/img/2022-11-29-Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/Untitled%203.png)

This means that at the validation stage, the prover marks a value for each bag from $0$ to $c-1$, if the mark is $0$ which indicates that the pocket is not selected. For each mark $i$, if there are $t$ bags that are this mark, the $t$ bags are mixed together to wash the cards, and finally verify whether each number appears $t$ times. This significantly reduces the number of calls for the shuffles function.

## 4.2 A Physical Zero-Knowledge Protocol with no Soundness Error

![Untitled](/img/2022-11-29-Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/Untitled%204.png)

There is no way to cheat this agreement.

## 4.3 A Protocol Using Scissors and a Sheet of Paper

![Untitled](/img/2022-11-29-Cryptographic-and-Physical-Zero-Knowledge-Proof-Systems-for-Solutions-of-Sudoku-Puzzles/Untitled%205.png)
