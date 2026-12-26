# Return probabilities and the scaling limit of the random Manhattan walk

[![LaTeX CI](https://github.com/nitromannitol/Random-Manhattan-Walk/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Random-Manhattan-Walk/actions/workflows/build.yml)

**[Lean formalization of the December 22 version](https://github.com/nitromannitol/Manhattan-Transience)**

[![Lean CI](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/build.yml)
[![Comparator audit](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/comparator.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/comparator.yml)

> [*Quenched return probabilities and displacement for the random Manhattan walk*](random-manhattan-walk.pdf) · [LaTeX source](random-manhattan-walk.tex)
>
> **AI-generated and unverified.** Version of December 17, 2026, with a notice and provenance added December 18. No person has verified the proofs.

Give each street of the square lattice a random one-way direction.
At each intersection a walker tosses a fair coin to decide whether to follow the horizontal street or the vertical one.
For a typical street map, how likely is the walker to be back at the starting point after a long time?

The manuscript proposes that the return probability decays with exponent $4/3$ and the displacement from the origin grows with exponent $2/3$.
It also proposes a scaling limit in which two Brownian paths determine the law of the walk.
The distinction between a fixed map and an average over maps is essential to both questions.

## The walk

Independently assign to each row $j$ and column $i$ of $\mathbb Z^2$ fair signs $\xi_j$ and $\eta_i$.
Write $\omega$ for the collection of signs.
From $(i,j)$ the two possible steps lead to $(i+\xi_j,j)$ and $(i,j+\eta_i)$, each with probability $1/2$.
The signs are chosen once. Every visit to a row or column sees the same direction.

Write $X_t$ for the position at time $t$.
For a fixed environment $\omega$ and starting point $x$, let $P_x^\omega$ and $E_x^\omega$ denote probability and expectation for the walk.
The **quenched** transition probability is

$$p_t^\omega(x,y)=P_x^\omega(X_t=y).$$

Write $\mathbb P$ and $\mathbb E$ for probability and expectation over the signs.
The **annealed** probability $\mathbb E p_t^\omega(x,y)$ averages over both sources of randomness.

The manuscript uses two clocks. In discrete time the walk takes one step per turn.
In continuous time each possible jump has rate one, so by time $t$ the expected number of jumps is $2t$.
Every step changes the parity of the coordinate sum.
A return time is *admissible* if it is positive in continuous time or a positive even integer in discrete time.

## What was known

[Ledger, Tóth and Valkó](https://arxiv.org/abs/1802.01558) proved superdiffusivity in dimensions two and three.
[Bou-Rabee and Peres](https://arxiv.org/abs/2609.07621) proved that the planar walk is transient for almost every orientation.
Thus for a typical map the walk visits the origin only finitely often.
The proposed estimates below quantify how quickly the probability of a visit falls and address the predicted displacement exponent.

## Main claims of the manuscript

### Theorem 1. Returns

For almost every environment, along admissible times,

$$\lim_{t\to\infty}\frac{\log p_t^\omega(0,0)}{\log t}=-\frac43.$$

The claim for the average over street maps is $\mathbb E p_t^\omega(0,0)\asymp t^{-4/3}$, where $\asymp$ means bounds above and below by positive constant multiples.

There is also a bound over a whole time interval.
For every $0<\delta<1$ there are deterministic constants $0<c_\delta<C_\delta$ such that for every sufficiently large integer $T$, with environment probability at least $1-\delta$,

$$c_\delta\le t^{4/3}p_t^\omega(0,0)\le C_\delta$$

at every admissible time $t$ in $[T,2T]$.
The set of good maps can depend on $T$.
The almost sure exponent alone would allow the normalized probabilities to fluctuate.

### Theorem 2. Collisions and transition probabilities

Start two walks at the origin on the same map, using independent coins.
Their probability of occupying the same site at time $t$, averaged over the map, is claimed to satisfy

$$\mathbb E\sum_{y\in\mathbb Z^2}p_t^\omega(0,y)^2\asymp t^{-4/3}.$$

For either clock and all $t\ge1$ the manuscript also gives $\sup_{x,y}\mathbb E p_t^\omega(x,y)\le C t^{-4/3}$ for an absolute constant $C$.
Here and below discrete times are integers.

### Theorem 3. Displacement

Fix $0<\delta<1/2$.
For either clock and all sufficiently large $T$, the claim is that a set of environments of probability at least $1-\delta$ has the following properties.
For every $s$ in $[T,2T]$ and absolute constants $c,C>0$,

$$c\delta s^{4/3}\le E_0^\omega |X_s|^2\le C\delta^{-1}s^{4/3}.$$

At each such time, with probability at least $1-\delta$ for the walk on that map,

$$c\delta^{3/2}s^{2/3}\le |X_s|\le C\delta^{-1}s^{2/3}.$$

The same set of maps works for all these times. The probability for the walk is evaluated at each time separately.

## Why the return lower bound is harder

Suppose we split a continuous-time walk halfway through its journey.
Write $u(y)$ for the probability of reaching $y$ from the origin in the first half and $v(y)$ for the corresponding probability with every street reversed.
Reversing the streets transposes the transition matrix.
The return probability is therefore

$$p_t^\omega(0,0)=\sum_y u(y)v(y).$$

A collision estimate controls the sum of squares of each density.
Two densities can have the same sum of squares and still concentrate on disjoint sets.
The proposed proof bounds the regions where each density is very small by estimating its logarithm.
Varying the splitting time then gives overlap at the required return time.

## The proposed scaling limit

Let $R$ be the spatial scale and put $T=R^{3/2}$.
At macroscopic time $s>0$ the rescaled position in continuous time is $X_{Ts}/R$.
In discrete time use step $\lfloor2Ts\rfloor$.
The partial sums of the row signs and of the column signs, divided by $\sqrt R$ on this spatial scale, give two independent two-sided Brownian motions in the limit.

**Theorem 61 and Sections 37–38.** The manuscript claims joint convergence of the rescaled environment, transition kernels and walks.
The Brownian pair determines a continuous, strictly positive transition density $\mathcal K(s,x,y)$.
Conditional on the pair, the limiting walk is a continuous Markov process with this density.
The pair determines the conditional law. Sampling a path still requires randomness.

**Section 42.** After averaging over the Brownian pair, the limiting path has stationary increments and is self-similar with index $2/3$.
Write $k_s(z)=\mathbb E\mathcal K(s,0,z)$ for its density at time $s$.
The proposed local limit theorem gives, in continuous time,

$$R^2\mathbb E p_{Ts}^\omega(0,y)=k_s(y/R)+o(1)$$

uniformly when $s$ stays in a compact subinterval of $(0,\infty)$ and $y/R$ stays in a bounded set.
For discrete time $n$, take $s=n/(2T)$ and replace the multiplier $R^2$ by $R^2/2$ on the compatible parity class.
On the other class the probability is zero.

## Reading the manuscript

| Where | What to look for |
| --- | --- |
| Pages 6–7 | Theorems 1–3, including the dependence on confidence |
| Sections 3–5 | Exit probabilities, collisions and displacement |
| Sections 6–10 | Time regularity, overlap and the return lower bound |
| Sections 29–38 | Comparison at two resolutions and construction of the limiting law |
| Sections 39–43 | Exceptional scales, local limits and leading constants |
| Provenance and prompt transcript | How the text was produced and what was checked |

## Development and verification

Ahmed Bou-Rabee chose the problem, wrote prompts, ran the AI agents and released the text.
The starting material included an AI-generated manuscript from December 11 and a ChatGPT text shared by Yuval Peres.
On December 17, AI agents extended and revised the argument in three rounds of simplification.
Only AI models have checked the proofs.
LaTeX CI compiles the manuscript and checks for unresolved references and citations.
The Lean CI and comparator badges refer to the separate `ManhattanScaling` library.
It follows an unpublished December 22 revision. The checks do not verify the December 17 manuscript linked above.

To build the PDF from the repository root, run the following command three times so that the contents and references settle.

~~~sh
pdflatex random-manhattan-walk.tex
~~~

## How to cite this text

Bou-Rabee and Peres are not the authors of this manuscript. Neither takes responsibility for its correctness or clarity.
Please use the citation on the first page.

> AI-generated text, unverified. *Quenched return probabilities and displacement for the random Manhattan walk.* Produced with AI agents run by A. Bou-Rabee. Version of 17 December 2026. https://github.com/nitromannitol/Random-Manhattan-Walk

```bibtex
@misc{random-manhattan-walk-ai,
  author       = {{AI-generated text, unverified}},
  title        = {Quenched return probabilities and displacement for the random {M}anhattan walk},
  howpublished = {\url{https://github.com/nitromannitol/Random-Manhattan-Walk}},
  note         = {Produced with AI agents run by A. Bou-Rabee. Version of 17 December 2026},
  year         = {2026}
}
```

This text will not be posted to arXiv. If we come to understand the arguments, we will write a human exposition, with its own authors, that cites this text and the people who produced it.

## License

The text is licensed under CC BY 4.0, as [LICENSE.md](LICENSE.md) says.
