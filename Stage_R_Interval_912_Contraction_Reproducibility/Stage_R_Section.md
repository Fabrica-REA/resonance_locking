### 7.18 Stage R — Interval continuation and the unresolved 912-step contraction inequality

#### 7.18.1 Scope and exact model used

This stage revisits the finite-dimensional delayed dissipative map used in Stages G–Q, without changing its constitutive coefficients. The augmented state has 36 coordinates, three independent integer delays $(m_I,m_{II},m_{III})=(1,3,5)$, global gain $\mu_0=3.86$, and mode-III memory weight $r_{III}=0.725$. The input is the 57-component candidate family with 64 Fourier harmonics per component from Stage P. **No experimental PMMA time-series calibration is asserted.** All reported normal-gain values concern this discrete phenomenological map.

Write the cyclic chart family and its approximate angular dynamics as

$$
K_j:\mathbb S^1\to\mathbb R^{36},\qquad
h_j:\mathbb S^1\to\mathbb S^1,\qquad j\in\mathbb Z/57\mathbb Z.
\tag{R1}
$$

For an exact invariant family the identity would be $F\circ K_j=K_{j+1}\circ h_j$. The degree-64 parameterizations available here satisfy this equation to high numerical accuracy, but their exact invariance has **not** been proved. Let $t_j=K'_j/\|K'_j\|$ and define the orthogonal normal projector

$$
P_j(\theta)=I_{36}-t_j(\theta)t_j(\theta)^T.
\tag{R2}
$$

The endpoint-projected 912-step map and the stepwise projected normal transfer are different objects unless the tangent bundle is exactly invariant:

$$
\mathcal B^{(n)}_{j,\theta}=P_{j+n}(\theta_n)
D F^n(K_j(\theta)) P_j(\theta),\qquad
\theta_{k+1}=h_{j+k}(\theta_k),
\tag{R3}
$$

$$
\mathcal T^{(n)}_{j,\theta}=B_{j+n-1}(\theta_{n-1})\cdots B_j(\theta),
\qquad B_j=P_{j+1}\circ h_j\; DF(K_j)P_j.
\tag{R4}
$$

On eight representative trajectories the numerical difference between the two gain calculations remained below $1.38\times10^{-12}$, consistent with the small, but nonzero, tangent-invariance defect of the candidate charts. Across 912 candidate chart nodes, the largest *numerical* relative tangent-transport defect was $3.20\times 10^{-11}$. Neither number is an interval bound in the angular continuum.

#### 7.18.2 Angular adaptive refinement

The Stage Q baseline used 16 phases on each of the 57 components, for 912 sampled starting conditions. Stage R added focused bisections around the largest gain intervals, giving 1,046 evaluations across the complete component index set. The maximum numerical gain at 912 steps was

$$
\max_{\mathrm{1046\;samples}}\|\mathcal B^{(912)}_{j,\theta}\|_2
=0.8810781031176139 < 1.
\tag{R5}
$$

The maximum was attained at component $j=20$, $\theta\approx0.441786467$. Thus the *sampled* contraction margin is $0.118921897$. Because adaptive bisection concentrated near observed maxima rather than giving interval upper bounds for every remaining angular cell, **(R5) is not a uniform mathematical inequality**.

#### 7.18.3 Interval enclosures of the local normal Jacobian

We evaluated the Fourier charts, their angular derivatives, the softmax allocation, the analytic model Jacobian, and both orthogonal normal projectors using `mpmath.iv` interval arithmetic at 42 decimal digits. The frozen binary64 coefficients are interpreted as exact input reals. For two representative angular boxes, the certified **entrywise** matrices yield the conservative singular-norm inequality

$$
\|B_j(\Theta)\|_2 \le
\sqrt{\|[B_j(\Theta)]\|_1\|[B_j(\Theta)]\|_\infty}.
\tag{R6}
$$

| Component and angle | Angular bisection depth | Interval upper bound on one-step $\|B\|_2$ | Numerical center $\|B\|_2$ |
|:--|--:|--:|--:|
| $j=20$, $\theta=0.441786467$ | 32 | 2.923290 | 2.172971 |
| $j=43$, $\theta=3.534291735$ | 32 | 3.533431 | 2.439544 |

These are **valid conservative upper bounds for the specified local intervals**, not lower bounds demonstrating expansion, and not bounds on the full 912-step product. They show that refinement alone does not turn the single-step normal transfer into a contraction in the unweighted Euclidean norm.

#### 7.18.4 Centered interval propagation and wrapping

Starting from a Fourier-parameterized angular box, the natural interval extension $[F]([X])$ was intersected with the centered mean-value enclosure

$$
[F]([X])\ \cap\ \left(F(c)+[DF]([X])([X]-c)\right),
\qquad c\in[X].
\tag{R7}
$$

The intersection is an enclosing interval box: it never removes a true image when the interval Jacobian is valid. The two forms substantially improve short-horizon state inclusion, but do not retain intercoordinate correlations indefinitely. The following table gives the first iteration at which the maximum coordinate width reached the prescribed threshold 0.5; the angles were subdivided successively and four different component labels were tested.

| Angular bisection depth | Component 0 | Component 13 | Component 20 | Component 43 |
|--:|--:|--:|--:|--:|
| 12 | 45 | 46 | 46 | 45 |
| 20 | 72 | 74 | 73 | 72 |
| 32 | 114 | 114 | 114 | 113 |
| 40 | 120 | 120 | 120 | 120 |

At depth 40, the interval half-width is approximately $1.79\times10^{-13}$ radians, and yet the coordinate box exceeds the useful-width threshold by approximately 120 iterations. This is *interval wrapping*, not demonstrated physical instability. The calculation, therefore, **fails to enclose the normal gain sharply throughout 912 steps**. It would be incorrect to extrapolate the sampled margin in (R5) into a rigorous uniform statement.

#### 7.18.5 A conservative analytic bound and its limitation

For $a_i\in[0,1]$, $p_i\ge0$, $\sum p_i\le1$, the model's nonnegative row-stochastic coupling matrix and its specified parameters yield the conservative first-order estimates

$$
\|DF(x)\|_\infty < 4.078,\qquad
\|DF(x)\|_1 < 4.557,\qquad
\|DF(x)\|_2 < 4.32.
\tag{R8}
$$

Submultiplicativity then supplies the fully conservative, but practically useless, global bound

$$
\|DF^{912}(x)\|_2 < 4.32^{912} \approx 10^{579}.
\tag{R9}
$$

The fact that a mathematically valid bound is enormously larger than unity, while sampled gains lie near 0.881, precisely locates the missing ingredient: a verified **moving-frame representation** that preserves stable-direction cancellations. It does not contradict the numerical evidence of transverse contraction.

#### 7.18.6 Conditional theorem and radii-polynomial status

Let $\mathcal T$ be a bounded normal transfer acting on continuous normal sections *of an already established invariant family*, equipped with a norm that controls the angular dynamics. If a validated, all-component, all-angle estimate

$$
\|\mathcal T^{912}\|\le c<1
\tag{R10}
$$

were available, then a Neumann-series construction would provide the inverse of $I-\mathcal T$, provided the normal transfer is correctly defined and bounded on that Banach space. One would still need rigorous residual, inverse-defect and nonlinear bounds to conclude existence of the curves through a radii-polynomial condition

$$
P(\varrho)=Y+(Z_1-1)\varrho+Z_2\varrho^2<0.
\tag{R11}
$$

Stage R did **not** obtain (R10) interval-rigorously and did **not** establish values for the complete $Y,Z_1,Z_2$. Consequently (R11) was **not** verified, and existence of the exact 57 invariant curves remains open. The numerical angular refinement, interval evaluation of local matrices, centered state inclusion and tangent/normal splitting are successful component tests, but not the requested final global certificate.

#### 7.18.7 Scientific implications and reproducibility

A suitable follow-up must use (i) Taylor-model or affine-arithmetic charts; (ii) rigorously propagated moving tangent/normal frames and chart transitions; (iii) interval QR/Lohner-type recentering at short, adaptive blocks; (iv) verified bounds for the remainder associated with the approximate invariance of $K_j$; and (v) branch-and-bound angular coverage until an **upper bound** below one is obtained for the complete 912-step normal transfer. If a certified upper bound remains above one, that failure must be reported without claiming a counterexample to true attraction.

The Stage R reproducibility package includes the unchanged Stage Q source map and degree-64 curves, adaptive samples, interval charts, explicit Jacobian evaluation, comparisons of endpoint and stepwise normal projections, and scripts for all figures. The scope of each numerical or interval calculation is labeled in the generated CSV data.
