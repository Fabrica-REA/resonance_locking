### 7.17 Stage Q — Global linearized-operator audit and radii-polynomial decision

The purpose of Stage Q is to determine whether the high-order 57-component candidate of Stage P satisfies the hypotheses of a computer-assisted existence theorem. We continue with the **same phenomenological 36-dimensional delayed map**, parameters $\mu_0=3.86$, $r_{III}=0.725$, modal delays $(1,3,5)$, and frozen order-64 Fourier parameterizations. We do not introduce new physical calibration. This distinction is essential: convergence of numerical invariant-curve approximations is not equivalent to a validated invariant-curve theorem.

#### 7.17.1 The full equation, the normal cocycle and its gauge

Let $j\in\mathbb Z/57\mathbb Z$ and let $K_j:S^1\to\mathbb R^{36}$ and $h_j:S^1\to S^1$ denote the explicitly frozen trigonometric approximations. The coupled invariance residual is

$$
\mathcal R_j(K,h)(\theta)=F(K_j(\theta))-K_{j+1}(h_j(\theta)).
$$

For the corrections $(u_j,\eta_j)$ the exact Fréchet derivative at the approximate objects is

$$
D\mathcal R_j[u,\eta]=DF(K_j)u_j-u_{j+1}\circ h_j-(K_{j+1}'\circ h_j)\eta_j.
$$

A pointwise normal gauge $\langle u_j,K_j'\rangle=0$ eliminates reparameterization freedom *at the level of the chosen finite candidate*. Let $t_j=K'_j/\|K'_j\|_2$ and $P_j=I-t_jt_j^T$. The corresponding projected normal transfer from source to destination can be written

$$
(\mathcal Tu)_{j+1}(h_j(\theta))=P_{j+1}(h_j(\theta))\,DF(K_j(\theta))\,P_j(\theta)\,u_j(\theta).
$$

This defines a concrete linear operator on continuous normal sections of the *approximate* component curves, provided the $h_j$ are circle diffeomorphisms. It is not yet a verified splitting for exact invariant circles.

#### 7.17.2 Interval-verified local inverses at all 57 component labels

We extended the frozen-phase interval calculation from three components in Stage P to **every one of the 57 components at $\theta=0$**. For each component we considered the matrix

$$
M_j=I-P_{j+1}(h_j(0))DF(K_j(0))P_j(0)
$$

and a floating-point approximate inverse $B_j$. Directed interval evaluation of $I-B_jM_j$, treating all binary64 chart inputs as exact real values, yielded an upper residual below $1.393\times10^{-14}$ for every component. Consequently, each of these specific $36\times36$ matrices is invertible by the inverse-perturbation lemma. The largest verified upper bound on the matrix inverse infinity norm was $36.6869$. This is a component-complete **pointwise**, but not angle-uniform, statement.

| Audited quantity | Stage Q result |
|:--|--:|
| Component labels with interval-verified frozen blocks | 57 / 57 |
| Matrix size | 36 × 36 |
| Maximum verified inverse defect $\|I-B_jM_j\|_\infty$ | $1.39244\times10^{-14}$ |
| Largest verified upper bound on $\|M_j^{-1}\|_\infty$ | 36.6869 |
| Angular positions with interval-verified blocks | Only $\theta=0$ |

#### 7.17.3 A certified obstruction to one-step normal contraction

A stronger negative result is available. At component $j=43$ and angle $\theta=0$, a numerically selected unit-normal witness vector was frozen as binary64 coefficients and reevaluated using 48-digit interval arithmetic. The projected Jacobian satisfies

$$
2.4189082833172524 < \frac{\|P_{44}DF(K_{43}(0))P_{43}u\|_2}{\|u\|_2}<2.4189082833172551.
$$

Thus $\|\mathcal T\|\geq2.41890828$ in the unweighted supremum of Euclidean normal norms, for these frozen candidate sections. **A direct one-step Neumann contraction argument cannot work in this norm.** This does not imply instability of the attractor and does not rule out a multistep inverse or adapted weighted norm.

#### 7.17.4 Multireturn screen on 912 independent starting points

We evaluated the projected tangent cocycle on all 57 component labels, with 16 starting angles per component, for a total of 912 starting conditions. The candidate normal at the destination was recomputed in the original local angular chart; endpoint drift from the frozen curves was below $1.61\times10^{-13}$ in the tested orbits.

| Number of map iterations | Largest sampled normal gain | Smallest sampled gain |
|--:|--:|--:|
| 1 | 2.43954 | 1.26251 |
| 57 | 3.17471 | 1.22276 |
| 114 | 2.84825 | 1.13124 |
| 228 | 2.44208 | 0.95652 |
| 456 | 1.75339 | 0.69367 |
| 912 | **0.88106** | 0.34945 |

The observed long-return contraction is a useful quantitative lead. Crucially, it is **not** a uniform enclosure: no verified bound has been computed over all $57$ circles and all continuous angles, and the projector is based on an approximate rather than a proved invariant tangent bundle.

#### 7.17.5 Conditional multistep inverse lemma

Consider a bounded normal transfer $\mathcal T$ on a Banach space of continuous normal sections. Let $N\geq1$. If there exists a rigorously established bound $\|\mathcal T^N\|\leq c<1$, then the normal cohomological operator $L=I-\mathcal T$ is invertible, with

$$
L^{-1}=\bigg(\sum_{k=0}^{N-1}\mathcal T^k\bigg)(I-\mathcal T^N)^{-1},
$$

and

$$
\|L^{-1}\|\leq\frac{\displaystyle\sum_{k=0}^{N-1}\|\mathcal T^k\|}{1-c}.
$$

This follows by the geometric-series identity $(I-\mathcal T)\sum_{k=0}^{N-1}\mathcal T^k=I-\mathcal T^N$. It permits transient normal amplification. **Stage Q does not verify the hypothesis**: $0.88106$ is a sampled maximum, not an interval upper bound on $\|\mathcal T^{912}\|$.

#### 7.17.6 Definitive radii-polynomial status

For a fully gauge-fixed Newton operator $\mathcal F$ and a candidate approximate inverse $A$ on a specified weighted Fourier Banach space, a standard sufficient test has the form

$$
P(r)=Y+(Z_1-1)r+Z_2r^2<0,\qquad r>0,
$$

where $Y$ controls $\|A\mathcal F(\bar x)\|$, $Z_1$ controls $\|I-AD\mathcal F(\bar x)\|$, and $Z_2$ controls the nonlinear derivative variation over the proposed ball. The Stage P interval analytic-strip bound $9.335\times10^{-16}$ beyond Fourier mode 128 controls **only the tail of the frozen invariance residual**. It is not a bound for any of the three full Newton constants.

| Required existence-proof condition | Stage Q verdict |
|:--|:--|
| Finite local inverses across all component labels at one fixed angle | Verified |
| Explicit interval witness against one-step contraction | Verified |
| Sampled long-return normal contraction | Observed, not certified uniformly |
| Uniform interval bound on $\|\mathcal T^{912}\|$ | Not obtained |
| Validated inverse of the full phase-gauge Fourier operator | Not obtained |
| Interval low-mode residual, nonlinear Lipschitz bound, complete $Y,Z_1,Z_2$ | Not obtained |
| Strict negative radii polynomial for an explicit $r>0$ | **Not established** |

Therefore **Stage Q is a negative certification outcome, not a theorem of existence or nonexistence**. The most promising route is a cone-adapted, block-multistep graph transform with rigorous interval bounds over the full angular domain, followed by validation of the gauge-fixed Fourier operator. Until this is accomplished, the 57 cyclic curves remain numerically extremely accurate candidates, not proved exact invariant objects. These conclusions are independent of the unresolved experimental validation of the fracture interpretation.
