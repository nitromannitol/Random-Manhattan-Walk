# Sharp superdiffusion and regularity for the planar Manhattan walk

Research brief for a persistent agent · 17 December 2026

## Question

Prove the discrete counterparts of all three main ASD theorems at the sharp nonperturbative scale. Resolve the scaling and local limits with leading constants, prioritizing the behavior across scales in one fixed environment. Work with one fair independent sign per entire row and column, equal choice of the two outgoing steps, and continuous time of total rate two. The initial site is zero. Use the embedded chain for the discrete statement.

## What is already available

* [Bou-Rabee and Peres](https://arxiv.org/abs/2609.07621) proved almost-sure transience. The older [Laplace result summary](../../results/02-laplace-moment-bound/README.md) is historical background.
* The [December 11 manuscript](../camp-bench-random-manhattan/results/manuscript.pdf) gives the two-sided annealed mean-square order at deterministic times. The [December 12 project referee report](../camp-bench-random-manhattan/referee/manuscript-referee-astra-high.md) found no gap. This is an internal check.
* The [December 17 source](manhattan_quenched_returns.tex) and [compiled PDF](manhattan_quenched_returns.pdf) include the earlier proofs as Parts I–III. From the first model definition to the end the supporting text agrees with the earlier source apart from the scope sentence. The new Sections 1–12 require their own review. The input TeX has SHA-256 491856c2039b98dbd021c66e1f5f2a4e2724d3ab0504fa9222dc79f3915a8fe3.
* [Initial deductions](deductions.md) ([PDF](deductions.pdf)) give conditional arguments for oscillation, deterministic cluster sets, a candidate limiting equation, and convergence of second moments along convergent subsequences. Check these before use.
* [Discrete ASD working proofs](discrete-ASD.pdf) ([source](discrete-ASD.md)) propose new moment, energy, exit and Poisson estimates. They are conditional and await independent review.

## First milestone — verify and repair the sharp estimates

Produce a theorem-by-theorem audit of the December 17 source, including its supporting Parts I–III. Check the simultaneous Brownian continuum bound, the contour argument, the resolvent pairing and the row-bias derivative. The earlier internal report is a guide. Verify the modified argument for summable errors in Proposition 8 separately. Trace the uniformity in frequency and time, the discrete parity analysis, the moments of random constants and the logarithm and overlap estimates in Propositions 9–10 and Section 12. Check the dependence on confidence and time in Proposition 5 and Theorems 1–3. Test both clocks. Repair gaps and identify any statements still conditional.

Recover the exact two-sided annealed orders at deterministic times for mean square, collisions and returns, the quenched interval estimates and the almost-sure exponents. Preserve the distinction between a bound simultaneous in the time parameter on quenched probabilities and a path event holding for all times. Review the two accompanying notes against the inputs actually established. Prioritize the trace, harmonic replacement, boundary smoothing and adjoint estimates in Section 7 of the discrete note.

## The discrete ASD theorems

Use the [Armstrong–Bou-Rabee–Kuusi manuscript](../../../Algebraic-Superdiffusion/algsuperdiff.tex) as the benchmark. Theorem A is at lines 145–183, B at 252–329, C at 375–416. See also the proofs starting at lines 9472 and 12485. The local revision specifies its own logarithmic powers and moment ranges. Use the [public paper](https://arxiv.org/abs/2601.22142) for context.

The independent line sums have stream fluctuations of order $R^{1/2}$. This corresponds to $\gamma=1/2$ by scaling. The ASD independent finite-range shell hypotheses do not follow from it. Two distant squares can share a row. At fixed $\gamma$ there is no perturbative error parameter. Seek optimal powers, actual distributions of leading coefficients, and matching lower bounds on errors. Work at the original lattice rates, uniformly under macroscopic rescaling, down to mesh size. Under the rescaling $x/R,t/R^{3/2}$ the symmetric second-order coefficient becomes $1/(2\sqrt R)$. The lattice rates of the centered generator $\nu\Delta+b\cdot\nabla_{\rm centered}$ require $\nu\ge1/2$. Avoid a spurious free $\nu\downarrow0$ limit at fixed mesh and drift.

### A. Quenched transport and tails

For $m_t=E^\omega_0 X_t$, $V_t=\operatorname{tr}\operatorname{Cov}^\omega_0 X_t$, quantify jointly
\[
 t^{-2/3}m_t,\quad t^{-4/3}V_t,\quad
 t^{-4/3}E^\omega_0|X_t|^2,\quad t^{4/3}p_t^\omega(0,0).
\]
Check the leading-order mean and inverse variance arguments in Sections 1–2 of the discrete note. Identify the limiting law and each leading constant, including the separate contributions of centering and fluctuations. Prove the best possible dependence on $p$ for their moments and those of the joint displacement and its running maximum. Separate the uniform-in-time problem, the large-time limit for fixed $p$, and rare events at the scale of ballistic travel. The corridor construction tests the uniform problem. The ASD $\sqrt p$ estimate has a restricted range even there.

Determine sharp quenched early-exit tails and the random threshold uniformly over starting sites in the middle third of a square. The predicted exit time is $R^{3/2}$. Test $\exp(-cR^3/t^2)$ in the range $R\lesssim t\ll R^{3/2}$ suggested by the ASD exit estimate. Determine its domain of validity and sharp replacement outside it, distinguishing Poisson jump counts, finite propagation in the embedded walk, and rare line configurations. Prove matching lower bounds where appropriate. Include exit distributions and the reverse walk.

### B. Renormalization at the level of the generator

For each deterministic square of side $R$, use the affine harmonic energy matrix $D_R^\omega$ in Section 3 of the discrete note. Check both matrix inequalities and moments of the inverse after division by $\sqrt R$. Establish the comparison simultaneously for all divergence data $g$ and boundary extensions $h$ in Section 7. Write $B_R=[g]_{1/2}+\|dh\|_\infty+\sqrt R[dh]_{1/2}$, and compare the solution $u$ with the solution $v$ for $\bar D_R\Delta$ with identical data, $\bar D_R\asymp\sqrt R$. Require joint bounds on
\[
 R^{-1}\|u-v\|_\infty,\qquad
 R^{-5/2}\left|\tfrac12\sum|du|^2-\bar D_R\sum|dv|^2\right|
\]
in units of $B_R$ and $B_R^2$ respectively. Identify how sharp the moment and tail bounds are for a single random constant per square. Verify the affine obstruction to vanishing error. Determine the best deterministic calibration, for instance $\bar D_R=\tfrac12\operatorname{tr}\mathbb E D_R^\omega$, and its leading constant. Relate this calibration rigorously to exit and trajectory observables before equating any of their constants.

Go beyond two separate upper bounds by identifying the limiting random Dirichlet response (solutions, energies and fluxes with an explicit convention for the stream constant) and its law across scales. Seek a quantitative approximation to this response by retaining the coarse random stream. Show which errors vanish with separation of scales and which fluctuations persist. Prove continuity or sensitivity estimates sufficient for A, C and the fixed-environment program.

### C. Anomalous regularization

Prove a positive, scale-uniform interior Hölder exponent, determine its optimum, and check endpoint losses. A precise target on a square $Q$ of side $R$ is
\[
 R^\alpha [u]_{C^\alpha(Q/3)}
 \le K_{Q,\alpha}\left(\operatorname{osc}_2(u,Q)+R[g]_{1/2}\right).
\]
Here $Q/3$ is concentric and $\operatorname{osc}_2$ is root mean square deviation. The estimate must be uniform over data for one environment event. Require scale-uniform tail bounds for $K_{Q,\alpha}$ and quantify deterioration at the endpoint. Test the upper obstruction $\alpha\le3/4$ in Section 5 of the note. The argument gives no lower bound on the attainable exponent.

Prove energy nonconcentration with a separate optimal exponent $\beta$. For $D=Q\cap Q_r(x)$ and all centers and dyadic $1\le r\le R$, seek
\[
 \left(\mathop{\mathrm{avg}}\limits_D |du|^2\right)^{1/2}
 \le C (R/r)^{1-\beta}\left[
 \left(\mathop{\mathrm{avg}}\limits_Q |du|^2\right)^{1/2}+
 R^{1/4}\left([g]_{1/2}+{\bf1}_{x\notin Q/3}
 (\|dh\|_\infty+\sqrt R[dh]_{1/2})\right)\right].
\]
Here the averages are over edges. Allow a random required scale gap $X_Q(\beta)$ with $\log_2(R/r)\ge X_Q(\beta)$ and seek an exponential tail in the gap with optimal exponent dependence. Derive the all-radii version with a random prefactor. Establish the boundary and interior cases separately. At fixed Hurst index Theorem L costs a factor $r^{-1/4}$ against unnormalized energy. Track this loss when converting between $\beta$ and $\alpha$.

**First regularity test.** Try to prove oscillation reduction for positive harmonic functions on annuli by combining the connected-path trace from Section 7 with a logarithmic energy estimate. Seek a deterministic criterion using only signs in a bounded set of line-index intervals, then quantify how often it holds along nested squares. Control shared rows and columns and the number of possible centers. A high probability for a single box does not imply exponential tails for a bad sequence of scales.

## One fixed environment across scales

Use natural logarithms. For $t\ge 1$ write
\[
 Q_t^\omega=\operatorname{Law}_0^\omega((t^{-2/3}X_{ts})_{s\ge0}),\quad
 R_t^\omega=t^{4/3}p_t^\omega(0,0),\quad
 M_t^\omega=t^{-4/3}E_0^\omega |X_t|^2 .
\]
Take weak convergence of path laws on the Skorokhod space on compact time intervals, specifying continuity of typical limiting paths. Set $Z_t^\omega=(Q_t^\omega,R_t^\omega,M_t^\omega)$.

**Frequency of scales.** Prove or disprove that for almost every environment there is a common deterministic probability law $\Pi$ such that
\[
 \frac{1}{\log T}\int_1^T\delta_{Z_t^\omega}\,\frac{dt}{t}
 \ \Longrightarrow\ \Pi .
\]
Identify $\Pi$ intrinsically. The first coordinate is itself a random probability measure. Also identify its barycenter, the limiting path law when the scale is sampled uniformly on a logarithmic axis. Prove convergence of the logarithmic means of $R_t^\omega$ and $M_t^\omega$ to finite positive constants by controlling tails. State the embedded analogue with harmonic weights on even times and the clock and parity normalization below.

**Exceptional scales.** Determine the almost-sure set of subsequential weak path laws, the liminf and limsup of $R_t^\omega$ and $M_t^\omega$, and their relation to the support of $\Pi$. Treat loss of tightness separately from weak accumulation. In particular, check the implication of Proposition 5 that almost all endpoint mass travels arbitrarily far to either side on different subsequences. Identify whether rare scales add points outside the support. Seek sharp envelopes where an endpoint is zero or infinite. Explain which exception sets depend on a chosen sequence of times. Ordinary convergence of the quenched path law would contradict the oscillation argument.

**First concrete test.** For a countable convergence-determining family of bounded Lipschitz functions $F$, put $A_L=L^{-1}\int_0^L F(Z_{e^u}^\omega)\,du$. Section 4 of the deductions suggests that the limsup and liminf are deterministic for the triple. To prove equality, try to obtain a summable variance bound along $L_j$ with $L_{j+1}/L_j\to1$, and convergence of the means. Boundedness bridges gaps. Test resampling signs inside and outside thick annuli of line indices at radius $t^{2/3}$ to approximate the observables by functions of disjoint signs at well-separated scales. Quantify the error from lines near zero that the walk repeatedly visits. Spatial ergodicity alone gives no decorrelation in scale. Include tightness and separate truncation estimates for unbounded observables.

## Scaling law and leading constants

Prove full convergence in distribution over environments of $Z_t$ to $\Pi$, or rigorously distinguish the scale average from the ordinary limit. Include the two rescaled partial-sum fields of the line signs as in Section 3 of the note. Identify the joint limit uniquely, testing the triangularly averaged integral equations and any additional selection condition derived from the lattice. One approach uses all finite collections of conditionally independent walks in the same environment. Determine if the limiting conditional law is determined by the Brownian fields alone. Derive the annealed path limit with its scaling and stationary increments. Prove
\[
 t^{-4/3}\mathbb E E_0^\omega|X_t|^2\longrightarrow
 c_M=\int m\,d\Pi(q,r,m)\in(0,\infty).
\]
Use uniform integrability explicitly. Give an intrinsic formula for each constant in terms of a uniquely specified limiting object and evaluate it further if possible.

**Local limit theorem.** For $s>0$, $x_t\in\mathbb Z^2$ and $t^{-2/3}x_t\to z$, prove
\[
 t^{4/3}\mathbb E p_{ts}^\omega(0,x_t)\longrightarrow
 k_s(z)=s^{-4/3}k_1(s^{-2/3}z),\qquad
 c_R=k_1(0)=\int r\,d\Pi(q,r,m)\in(0,\infty).
\]
Identify the density version and seek locally uniform convergence away from time zero. Derive the joint limit in distribution of the normalized quenched kernel at prescribed macroscopic points and its fixed-environment logarithmic analogue. For the embedded walk use $n\sim2ts$, impose $n\equiv x_{t,1}+x_{t,2}\pmod2$ and multiply the embedded kernel by $t^{4/3}/2$. Thus at step $n$ the annealed mean square should be asymptotic to $c_M(n/2)^{4/3}$ and the even return to $2c_R(n/2)^{-4/3}$. Justify these transfers separately.

Try time projection from Section 10 followed by spatial projection of time averages using Sections 2 and 8. Prove strong space-time $L^2$ compactness and control tails. Integrate the Chapman–Kolmogorov split over an interval of splitting times as in Section 12. A marginal path limit alone does not determine the product of the two kernels. Include the translated reversed environment for a shifted endpoint.

## Deliverables and stopping rule

Keep the inputs intact. Maintain a handoff with exact statements, proof dependencies, unsuccessful ideas, and the next concrete lemma. Write standalone TeX with a compiled PDF and a separate adversarial proof check. Record genuine partial results, including any unresolved uniqueness or regularity issue. Full success requires a checked resolution of the sharp estimates, discrete A–C, fixed-environment behavior, path law and local limit with constants. If a target fails, prove the obstruction to that precise claim and pursue the strongest correct replacement. A failure of ordinary quenched convergence leaves the scale-average and annealed goals open. Sharp orders, tightness and simulations are milestones. No public posting or external communication is part of this brief.
