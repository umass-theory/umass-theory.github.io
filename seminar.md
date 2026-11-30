---
layout: seminar
title: Theory Seminar
---
Welcome to the Fall 2026 series of the **University of Massachusetts Computer Science Theory Seminar**. The seminar is **noon-1 pm on Wednesdays** in **Room 140, in the Computer Science Building (CSB) at UMass Amherst**, and is free and open to the public. The faculty host this semester is [Andrew McGregor](https://people.cs.umass.edu/~mcgregor/). If you are interested in giving a talk, please email the faculty host, or [Adam Lechowicz](https://adamlechowicz.github.io/#contact). Note that in addition to being a public lecture series, this is also a one-credit graduate seminar (**CompSci 891M**) that can be taken repeatedly for credit.

<hr>

<hr>

#### Fall 2026 Schedule of Speakers

**NOTE:** In order to ensure you get weekly updates for all the talks, please make sure you are part of the **seminars@cs.umass.edu** mailing list. If you wish to give a talk, or would like to nominate someone to give one, please email us to let us know!

<hr>

##### Organizational Meeting
*Wednesday, September 9th @ noon*

<hr>

##### Operator Learning Through the Lens of Linear Algebra

[Cameron Musco](https://people.cs.umass.edu/~cmusco/) (UMass Amherst) --  *Wednesday, September 16 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
Traditional machine learning methods seek to learn functions that map vector-valued input data to scalar-valued outputs or labels. Increasingly, however, applications in scientific machine learning (SciML) and other areas require models that map vector-valued data to vector-valued data. Such operator learning methods have been critical to recent breakthroughs in computational science, including on AI-driven methods for weather prediction, PDE solving, and more.

In this talk, I will discuss a research program that seeks to understand the sample complexity of operator learning, which is a critical bottleneck in many applications. We focus in particular on the problem of learning linear operators -- i.e., matrices. Even this restricted setting leads to many interesting theoretical questions. I will highlight recent work that tackles some of these questions by leveraging tools from randomized numerical linear algebra (RandNLA). I will also discuss our efforts to develop a general learning theory for linear operators.

</details>
<details markdown="1">
<summary>Bio</summary>

Cameron Musco is an Associate Professor in UMass Amherst's Manning College of Information and Computer Sciences, where he is a member of the Theory Group.  He studies algorithms, working at the intersection of theoretical computer science, numerical linear algebra, and machine learning. His group's research is supported in part by an NSF CAREER Award and a Google Research Scholar Award.  Before UMass, he completed his Ph.D. in the Theory of Computation Group at MIT, advised by Nancy Lynch, and before MIT, he studied Computer Science and Applied Math at Yale.

</details>

<hr>

##### Distance-Preserving Encryption for Natural-Language Embedding Vectors

[Charanjit S. Jutla](https://simons.berkeley.edu/people/charanjit-jutla) (IBM T. J. Watson Research Center) --  *Wednesday, September 23 @ **12:30pm, LGRC A215 (special time & place)***
<details markdown="1">
<summary>Abstract</summary>
  
We study symmetric encryption of high-dimensional embedding vectors that preserves enough
geometric structure to support (approximate) nearest-neighbor search on ciphertexts. Since usual
chosen-plaintext attack (CPA) model security is unlikely, we focus on restricted attacks such as single
snapshot attacks with limited known plaintexts. Our scheme encrypts a vector by sending it through a secret
Isometric transform followed by adding noise, a la LWE. Because a rotation preserves all pairwise distances, the
residual structure available to a snapshot adversary is exactly a distance-labeled graph, so plain-
text recovery reduces to a constrained, average-case subgraph-isomorphism problem. Our main
technical contribution is evidence that this problem resists the dominant algorithmic paradigm, i.e. Ullman's
pruning-and-backtracking.

</details>
<details markdown="1">
<summary>Bio</summary>

Charanjit Jutla received his PhD in Computer Science from the University of Texas at Austin in 1990. Since then he has been a Research Staff Member at the IBM T. J. Watson Research Center. His research focuses in the fields of Cryptography, Coding Theory and Complexity Theory. Among his various contributions to cryptography, he invented the first single-pass Authenticated Encryption Scheme. He is the author of several papers and patents in the field of cryptography. He has been on the program committee of various international cryptography conferences.

</details>

<hr>

##### When do Infinite-Width Neural Networks explain Finite-Width Networks

[Margalit Glasgow](https://margalitglasgow.github.io/) (MIT) --  *Wednesday, September 30 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
A longstanding question in deep learning theory asks why gradient descent (GD) finds good solutions in non-convex neural-network optimization landscapes. One compelling theory is that overparameterization makes the optimization landscape benign, leading GD to find global optima. These global convergence guarantees have even been proven rigorously in some settings for infinite-width neural networks. In this talk, I'll address the question of when such infinite-width convergence guarantees can be transferred to finite-width 2-layer networks. I'll show that whenever the convergence rate of the infinite-width network is faster than 1/t^2, comparable guarantees can be attained in finite-width networks. A key takeaway of our result is that whenever the convergence rate of the infinite-width, population-loss dynamics is faster than 1/t^2 , we can attain a loss of ϵ with only poly(d/ϵ) neurons, training samples, and GD steps.

</details>

<hr>

##### Towards tight approximation algorithms for maximizing Nash Welfare

[Vignesh Viswanathan](https://people.cs.umass.edu/~vviswanathan/) (UMass Amherst) --  *Wednesday, October 7 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
My talk will be about the problem of dividing a set of indivisible items among agents with differing preferences over these items. The goal of this problem is to compute an allocation that maximizes some objective usually related to fairness and/or efficiency. I will focus on the objective of Nash welfare, which is widely regarded as an objective that (almost) perfectly balances fairness and efficiency.

Despite its popularity, the approximability of max Nash welfare allocations still remains an open question with there being a gap between the best approximation algorithm and the best inapproximability result. I will discuss the following two results making progress on this open question from both directions:

(1) I will present an $$(e^{1/e} - c)$$-approximation algorithm for maximizing Nash welfare for some small constant $$c$$.
(2) I will show that the max Nash welfare is inapproximable by a factor of 1.076 unless the unique games conjecture is false.

</details>

<hr>

##### Understanding Graph-Based Nearest-Neighbor Search: Limits and Possibilities

[Mohammadreza Daneshvaramoli](https://moreda-a.github.io) (UMass Amherst) --  *Wednesday, October 14 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
A simple way to search a large collection of vectors is to connect them in a graph and follow edges toward points closer to the query. Methods based on this idea work remarkably well in practice, but when can we prove that they are fast? In this talk, I will discuss two recent projects approaching this question from different directions.

First, I will show that a broad class of greedy graph-based search methods can require a linear number of distance computations in the worst case, even if we only want an approximate nearest neighbor. However, adding extra vertices, called Steiner points, changes the picture: we can use them to simulate locality-sensitive hashing and obtain sublinear query time.

The second project starts with a geometric question: given a set of points, can we choose two of them so that splitting the dataset according to which one is closer gives two reasonably balanced parts? We show that this is always possible in Euclidean space, with balance depending polynomially on the dimension. The key is a connection to self-approaching sequences—sequences whose points become progressively closer to every other point. I will explain this connection and how it leads to navigable graphs with routing time polynomial in the dimension and logarithmic in the dataset size, using a variant of greedy routing.

</details>

<hr>

##### Graph Stream Matchings: Some Results, Surveyed & Simplified

[Andrew McGregor](https://people.cs.umass.edu/~mcgregor/) (UMass Amherst) --  *Wednesday, October 21 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
You observe a stream of edges being inserted and deleted in a graph. You have limited memory. What can you compute about the graph? Surprisingly, quite a lot. In this talk, we will focus on recent work on the classic graph problem of computing large matchings. We'll consider the problem for arbitrary graphs and for graphs of bounded arboricity.

</details>

<hr>


##### Clifford Circuit Synthesis for Distributed Quantum Architectures with Arbitrary Network Topology

[Tuomas Laakkonen](https://tuomas56.github.io/) (MIT) --  *Wednesday, October 28 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
To achieve large-scale fault-tolerant quantum computation, it may be easier to combine many small sets of qubits than to construct a single large set. For example via quantum error correction with block codes, or distributed quantum processors utilizing shared entanglement. In these regimes, the time or error budget of the overall quantum computation may be dominated by non-local operations. Hence, given a quantum circuit, it is worthwhile to minimize the number of these operations.

This is likely a hard problem in general, but for an important subset of quantum circuits, Clifford circuits, we show how to compute an asymptotically optimal solution in polynomial time. The method is based on generalizing Gaussian elimination to block matrices and can handle architectures with many partitions, where the connectivity between partitions is arbitrarily restricted. This can be extended to a heuristic algorithm for arbitrary circuits which integrates cleanly with existing approaches for optimizing other metrics, such as T-count.

</details>
<details markdown="1">
<summary>Bio</summary>

Tuomas Laakkonen is a PhD student at MIT, with research interests including fault-tolerant quantum circuit optimization and quantum algorithms for differential equations. Previously, they worked at Quantinuum, on quantum algorithms for approximating topological invariants, and completed an MSc at the University of Oxford, studying the connection between tensor networks and counting complexity. 

</details>

<hr>

##### Fair Allocation with Dichotomous Preferences over Item Complements

[Yair Zick](https://www.cics.umass.edu/about/directory/yair-zick) (UMass Amherst)  --  *Wednesday, November 4 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
We study the problem of fair allocation when agents have dichotomous preferences over groups of, rather than individual, items. 
These preferences naturally extend existing models, and have a natural interpretation in settings such as course allocation.
First, we show that this seemingly minor extension results in computational intractability barriers: computing a utilitarian or Nash-optimal allocation with item complements is NP-hard. However, we present poly-time algorithms that compute 1/2-max-USW allocations and approximately optimal Nash welfare. While PO+EF-1 allocations may not exist in the synergistic preference setting, it is possible to compute 1/3-approximately max-USW EF-X allocations in polynomial time; furthermore, these allocations offer each agent i a utility of at least $(MMS_i - 2)/(3 + 1/n)$, where MMS_i is agent i's maximin share guarantee.
While the standard dichotomous binary submodular setting admits simple sequential techniques for computing fair and efficient allocations, our results for the complements setting require more complex tools from combinatorial optimization.

</details>

<hr>

<!-- ##### Peeling Half the Onion: Embedding $k$-Outerplanar Graphs into $L_1$ and Trees

[Vinayak](https://groups.cs.umass.edu/theory/) (UMass Amherst) --  *(special time!) Thursday, November 12 @ 3pm, CSL E239*
<details markdown="1">
<summary>Abstract</summary>
  
How well can the shortest path distances of a graph be represented by distances in the $L_1$ metric? This geometric question is closely connected to multicommodity flows: a low-distortion embedding bounds the gap between sparsest cut and maximum concurrent flow. A longstanding conjecture (with a proof recently proposed by OpenAI) states that every planar graph metric admits an $L_1$ embedding with constant distortion.

In this talk, I will first introduce the $L_1$-embedding framework and talk about the landscape surrounding this conjecture. I will then discuss our recent work on $k$-outerplanar graphs: planar graphs that can be exhausted by $k$ rounds of deleting vertices on the outer face of their planar embedding. We show that their shortest path metrics embed into $L_1$, and more strongly into distribution over trees, with distortion polynomial in $k$, improving the previous exponential dependence. I will discuss our new ``onion-peeling" approach, which removes half the layers at each recursive step, and explain how random partitions and Steiner point removal allow us to combine embeddings across layers while controlling distortion.

This is based on joint work with Hsien-Chih Chang, Jonathan Conroy, William Eliot, and Hung Le.

</details>

<hr> -->

##### A Polynomial Coreset for Furthest Neighbor in Planar Metrics

[Hector Tierno](https://groups.cs.umass.edu/theory/) (UMass Amherst) --  *Wednesday, November 18 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
We study the worst-case minimum size of an \eps-coreset for approximate furthest neighbors (equiv. 'strong' 1-center) in planar metrics. To do so, we show that the maximum size of the coreset is bounded by a function of the maximum number of pairs (the index) of a structure called an \eps-comatching. The \eps-comatching index is related to \eps-scattering dimension, introduced by Abbasi et al. in 2023 as a sibling notion to doubling dimension.
In particular, a result of Pilipczuk and Bourneuf bounds the \eps-scatter dimension by 2^poly(1/\eps) in planar metrics, which implies a matching 2^poly(1/\eps) bound on the size of \eps-coreset for approximate furthest neighbors. The \eps-scattering dimension has an exponential 2^poly(1/\eps) lower bound in planar metrics, in contrast, we show that the \eps-comatching index is bounded by a polynomial, yielding a poly size \eps-coreset.

</details>
<details markdown="1">
<summary>Bio</summary>

Hector Tierno is a graduate student at the College of Information and Computer Sciences, UMass Amherst. Prior to that, he obtained a B.Sc (joint mathematics and computer science) from Harvey Mudd College in 2023. His research interests include planar graphs, digraphs, and algorithms.

</details>

<hr>

##### No Meeting -- Thanksgiving Break
*Wednesday, November 25 @ noon*

<hr>

##### Information Asymmetry: New Frontiers

[Konstantin Zabarnyi](https://zabarnyi.cswp.cs.technion.ac.il) (Yale) --  *Wednesday, December 2 @ noon*
<details markdown="1" open="1">
<summary>Abstract</summary>
  
The economic importance of such fields as strategic communication, mechanism design, and contract design naturally leads to the following question: How to strategically plan the information flow in a setting with asymmetric information? In this talk, I shall present our recent contributions to some of the underexplored settings with information asymmetry from the algorithmic perspective.

The two leading paradigms for strategic communication are Bayesian persuasion, which assumes that the sender of information can commit to an information disclosure policy, and cheap talk, in which the sender conveys information without any commitments. We initiate the study of computational aspects of cheap talk. We show that unlike in Bayesian persuasion, finding the optimal behavior in cheap talk (both for the sender and the receiver) is NP-complete. However, we identify natural special cases in which cheap talk is computationally tractable.

In the framework of multi-receiver Bayesian persuasion, we analyze scenarios with intricate communication structures. We provide polynomial-time algorithms for solving multi-receiver persuasion in which the communication structure hierarchy is given by a directed forest, provided that the sender’s utility function is either modular or symmetric. We also provide approximation algorithms for the supermodular and submodular cases, with the approximation ratio depending linearly on the depth of the forest. These results improve multiple well-known computational tractability results on private Bayesian persuasion to much more general frameworks using techniques inspired by optimal transport theory.

</details>
<details markdown="1" open="1">
<summary>Bio</summary>

Konstantin Zabarnyi is a postdoc at the Center for Algorithms, Data, and Market Design at Yale, hosted by Dirk Bergemann and Yang Cai. His research interests include strategic communication, mechanism design, contract design, and robustness, with a special focus on algorithmic aspects and applications to multi-agent systems. He earned his Ph.D. in computer science at the Technion – Israel Institute of Technology, advised by Yakov Babichenko and Inbal Talgam-Cohen. His Ph.D. thesis was awarded the SIGecom Doctoral Dissertation Award. During his Ph.D. years, he was awarded the PBC (VATAT) Scholarship in Data Science, the Student Research Prize for Cross-PI Collaboration in Data Science Funded by PBC (VATAT), and an Outstanding Teaching Assistant Award from the Technion.

</details>

<hr>

##### Qubits on Rails: Multi-Agent Routing for Neutral-Atom Quantum Processors

[Phillip Weinberg](https://www.linkedin.com/in/phillip-weinberg-a8a55262/) (QuEra Computing) --  *Wednesday, December 9 @ noon*
<details markdown="1" open="1">
<summary>Abstract</summary>
  
In a neutral-atom quantum computer, the qubits are individual atoms held in a grid of optical traps. A two-qubit gate can only be applied to two atoms that sit next to each other. Compiling a quantum program therefore involves a transport problem in addition to gate scheduling. Atoms must be moved repeatedly so that each pair of qubits the circuit entangles is brought together before its gate. The device that moves the atoms is an acousto-optic deflector (AOD), and its geometry determines which moves are possible. An AOD draws a set of horizontal and vertical lines across the plane of the processor. Each intersection of a horizontal and a vertical line forms an optical trap, which can hold an atom and carry it along as the lines move. The lines can slide, but they can never cross, merge, or split. 

On top of this primitive, we define a graph embedded in the processor plane whose nodes are trap locations and whose edges, called lanes, are the possible transport paths for atoms. The lanes are grouped into buses. A bus is a set of lanes whose sources and destinations both satisfy the AOD constraint, so the lanes of a bus can be used in the same move. This turns a continuous control problem into a discrete one, which we reformulate as a multi-agent pathfinding (MAPF) problem with a twist. Agents do not move individually. Each step selects one bus and one rectangle of atoms that move together, so a shape constraint on the move itself is added to the usual collision rules. We examine which standard MAPF techniques carry over to this setting and which do not. A final extension concerns the use of two AODs. With two AODs, the forward and backward moves along a lane can be executed at the same time, which exchanges the atoms at its two ends. Lane routing then becomes a token swapping problem on the lane graph, where the rectangle constraint determines which swaps are available.

</details>
<hr>

<!-- ##### TBD

[TBA](https://groups.cs.umass.edu/theory/) (TBA) --  *Wednesday, October 24 @ noon*
<details markdown="1">
<summary>Abstract</summary>
  
Abstract TBA

</details>
<details markdown="1">
<summary>Bio</summary>

Bio TBA

</details>

<hr> -->

#### Past Seminars Archive

[Spring 2026](https://theory.cs.umass.edu/seminar-s26)

[Fall 2025](https://theory.cs.umass.edu/seminar-f25)

[Spring 2025](https://theory.cs.umass.edu/seminar-s25)

[Fall 2024](https://theory.cs.umass.edu/seminar-f24)  

