# Return probabilities and the scaling limit of the random Manhattan walk

[![LaTeX CI](https://github.com/nitromannitol/Random-Manhattan-Walk/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Random-Manhattan-Walk/actions/workflows/build.yml)
[![Lean CI](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/build.yml)
[![Comparator audit](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/comparator.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Manhattan-Transience/actions/workflows/comparator.yml)

> [*Return probabilities and scaling limit for the random Manhattan walk*](random-manhattan-walk.pdf) · [LaTeX source](random-manhattan-walk.tex)
>
> **AI-generated and unverified.** Draft of December 22, 2026. No person has verified the proofs.

[Lean statements and proofs](https://github.com/nitromannitol/Manhattan-Transience/blob/main/ManhattanScaling/MainTheorems.lean) cover the main results in Section 1.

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

### Theorem 1.1. Returns

For almost every environment, along admissible times,

$$\lim_{t\to\infty}\frac{\log p_t^\omega(0,0)}{\log t}=-\frac43.$$

The claim for the average over street maps is $\mathbb E p_t^\omega(0,0)\asymp t^{-4/3}$, where $\asymp$ means bounds above and below by positive constant multiples.

The bounds also hold throughout a time interval.
There are constants $C,\beta>0$ and, for every $q\ge1$, a constant $C_q$.
For every power of two $K\ge4$ and integer $T\ge C K^\beta$, with probability at least $1-C_q K^{-q}$ over the map,

$$e^{-C K^\beta}\le t^{4/3}p_t^\omega(0,0)\le CK$$

at every admissible time $t$ in $[T,2T]$.
The set of good maps can depend on $T$.
The almost sure exponent alone would allow the normalized probabilities to fluctuate.

### Theorem 1.2. Collisions and transition probabilities

Start two walks at the origin on the same map, using independent coins.
Their probability of occupying the same site at time $t$, averaged over the map, is claimed to satisfy

$$\mathbb E\sum_{y\in\mathbb Z^2}p_t^\omega(0,y)^2\asymp t^{-4/3}.$$

For either clock and all $t\ge1$ the manuscript also gives $\sup_{x,y}\mathbb E p_t^\omega(x,y)\le C t^{-4/3}$ for an absolute constant $C$.
Here and below discrete times are integers.

### Theorem 1.3. Displacement

Fix $0<\delta<1/2$.
For either clock and all sufficiently large $T$, the claim is that a set of environments of probability at least $1-\delta$ has the following properties.
For every $s$ in $[T,2T]$ and absolute constants $c,C>0$,

$$c\delta s^{4/3}\le E_0^\omega |X_s|^2\le C\delta^{-1}s^{4/3}.$$

At each such time, with probability at least $1-\delta$ for the walk on that map,

$$c\delta^{3/2}s^{2/3}\le |X_s|\le C\delta^{-1}s^{2/3}.$$

The return bound $p_s^\omega(0,0)\le C\delta^{-1}s^{-4/3}$ holds on that set as well.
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

### Theorems 1.4 and 1.5. The scaling limit

Add up the row directions and the column directions separately.
On a spatial scale $R$, dividing each sum by $\sqrt R$ gives two independent Brownian motions in the limit.
Theorem 1.4 says that these two paths determine a random transition density.
In continuous time, scale space down by $R$, time by $R^{3/2}$ and multiply the transition probabilities by $R^2$.
The interpolated densities converge in law, locally uniformly for positive times, jointly with the two rescaled sums.
In discrete time the walk takes twice as many steps and occupies just one parity class, so the density factor is $R^2/2$ on that class.

Theorem 1.5 gives convergence of the conditional path laws together with the rescaled environment.
The limit starts at the origin and is Markov given the Brownian paths.
Its paths are locally Hölder continuous of every order below $2/3$.

**Corollary 1.6** gives positive, finite leading constants for the averaged return probability, collision probability and mean-square displacement.
**Proposition 1.7** shows that for any fixed $a>0$ and $0<\varepsilon<1$, at each sufficiently large time $t$ a positive fraction of maps give the walk probability at least $1-\varepsilon$ of moving at least $a t^{2/3}$ to the right.
The fraction is bounded below independently of $t$.

## Development and verification

Development is by Ahmed Bou-Rabee, Yuval Peres and Linzhi Yang.
The end of the introduction describes how AI models produced the text.
AI agents wrote the Lean statements and proofs in [ManhattanScaling](https://github.com/nitromannitol/Manhattan-Transience/tree/main/ManhattanScaling).
The Lean CI and comparator badges track that repository.
Lean checks proofs of the formal statements. Whether those statements capture the intended mathematics still needs human review.
LaTeX CI builds the paper and checks its references and citations.

## Build the paper

Run these commands from the repository root with TeX Live installed.

~~~sh
pdflatex random-manhattan-walk.tex
bibtex random-manhattan-walk
pdflatex random-manhattan-walk.tex
pdflatex random-manhattan-walk.tex
pdflatex random-manhattan-walk.tex
~~~

## How to cite this text

> AI-generated text, unverified. *Return probabilities and scaling limit for the random Manhattan walk.* Produced with AI agents run by A. Bou-Rabee. Version of 22 December 2026. https://github.com/nitromannitol/Random-Manhattan-Walk

```bibtex
@misc{random-manhattan-walk-ai,
  author       = {{AI-generated text, unverified}},
  title        = {Return probabilities and scaling limit for the random {M}anhattan walk},
  howpublished = {\url{https://github.com/nitromannitol/Random-Manhattan-Walk}},
  note         = {Produced with AI agents run by A. Bou-Rabee. Version of 22 December 2026},
  year         = {2026}
}
```

## License

The text is licensed under CC BY 4.0, as [LICENSE.md](LICENSE.md) says.
