# Appendix V — Stage R: Interval audit of 912-step normal contraction

## V.1 Input provenance, frozen parameters, and reproducibility scope

Source computation: the verified *Stage Q* package, together with its bundled Stage P high-order candidate (`srcP/P_candidate_q64.npz`). The model, 36-dimensional augmented state, normalized energetic allocation, and the 57 cyclic components were not redefined. In particular, this is a mathematical verification attempt on a dimensionless surrogate, not a claim about observed PMMA branching thresholds.

The scalar parameters used are $\mu_0=3.86$, $r=(0.7,0.7,0.725)$, $\alpha_i=0.28$, $\gamma=(0.198,0.202,0.204)$, $\kappa=(3.52,3.49,3.54)$, $s=(1,1.005,0.987)$, $m=(1,3,5)$, and $u_0=2$. The coupling matrix is

$$
W=\begin{pmatrix}
0.960&0.024&0.016\\
0.016&0.960&0.024\\
0.024&0.016&0.960
\end{pmatrix}.
$$

### V.1.1 Exact source artifacts

The bundle preserves the original `P_candidate_q64.npz` and Python model implementation from the Stage Q archive. All new scripts use these artifacts without manually re-entering the 57 Fourier coefficient arrays. The floating-point coefficients are interpreted as exact input real numbers by converting their binary64 values into decimal representations before interval operations. A SHA-256 manifest is supplied.

## V.2 Analytic Jacobian and normal quotient map

Let $z=W a$, $z_d=W a_d$, $p_i$ be energy fractions, and $e_i(a_d)$ be the softmax fraction for channel $i$. For each activation equation, the nonzero Jacobian blocks are

$$
\frac{\partial F_i}{\partial a_j}
=(1-r_i)\mu_0s_i(1-\gamma_i p_i)(1-2z_i)W_{ij},
$$

$$
\frac{\partial F_i}{\partial a_{j,k-m_j}}
=r_i\mu_0s_i(1-\gamma_i p_{i,d})(1-2z_{i,d})W_{ij},
$$

$$
\frac{\partial p_{i,k+1}}{\partial a_{j,k-m_j}}
=\alpha_i\kappa_j e_i(\delta_{ij}-e_j).
$$

Derivative terms with respect to current/delayed energy shares and all shift-register coordinates are incorporated exactly as in the original Stage Q program. The candidate tangent and normal projectors are

$$
t_j(\theta)=\frac{K'_j(\theta)}{\|K'_j(\theta)\|},\qquad
P_j(\theta)=I-t_j(\theta)t_j(\theta)^T.
$$

The *one-step projected transfer* $B_j=P_{j+1}\,DF(K_j)P_j$ admits rigorous interval evaluation on a fixed angular box. The *912-step product* requires additional validated chart transport and cannot be inferred from the one-step interval matrices alone. In an exact tangent-invariant splitting, endpoint and stepwise projections represent the normal quotient dynamics. For the approximate charts, their difference must be controlled rather than presumed zero.

In 912 sampled component/angle nodes, the maximum relative tangent covariance defect was $3.193\times10^{-11}$ and the maximum normal leakage was $8.047\times10^{-12}$. In eight additional multi-return trajectories the endpoint and stepwise projected 912-step gains differed by at most $1.371\times10^{-12}$. These are numerical evaluations, not continuum interval bounds.

## V.3 Angular refinement

The baseline consists of 57 components and 16 equally spaced angles. Focused bisection of the intervals adjoining observed maxima produced 1,046 evaluations. The largest numerical value was $0.8810781031176139$, at component 20 and angle approximately $0.441786466911$ radians. The result reproduces the earlier long-horizon contraction evidence, but no adaptive cell was accepted or rejected using an interval upper bound. The mesh is therefore not a branch-and-bound certification.

## V.4 Local interval matrix enclosures

The script `stage_R_interval_normal.py` evaluates the exact degree-64 Fourier polynomials with `mpmath.iv` precision set to 42 decimal digits, including the phase map $h_j$ and derivatives. It constructs an interval enclosure for each coefficient of the 36-by-36 normal Jacobian and then uses its interval absolute row and column sums. Selected results:

| Component | Angle | Bisection depth | Conservative upper bound $\|B\|_2$ | Numerical gain at center |
|---:|---:|---:|---:|---:|
| 20 | 0.441786467 | 8 | 2.924446 | 2.172971 |
| 20 | 0.441786467 | 32 | 2.923289 | 2.172971 |
| 43 | 3.534291735 | 8 | 3.550290 | 2.439544 |
| 43 | 3.534291735 | 32 | 3.533431 | 2.439544 |

The upper bounds are guaranteed for these angular boxes only. They are not estimates of a 912-step normal-product bound, and upper bounds greater than one do not prove a trajectory expands.

## V.5 Directed interval propagation and centered enclosure

For an interval state box $[X]$, the two simultaneously evaluated inclusions are

$$
[F]([X])\quad\text{and}\quad
F(c)+[DF]([X])([X]-c),\qquad c\in[X].
$$

Their interval intersection encloses the true image of $[X]$. The second expression is a mean-value enclosure and is not a full Lohner affine-arithmetic representation: it stores an axis-aligned interval box after every step, so correlations are lost. The stopping criterion in the experiment was coordinate-width 0.5.

| Component | Depth 12 | Depth 20 | Depth 32 | Depth 40 |
|---:|---:|---:|---:|---:|
| 0 | 45 | 72 | 114 | 120 |
| 13 | 46 | 74 | 114 | 120 |
| 20 | 46 | 73 | 114 | 120 |
| 43 | 45 | 72 | 113 | 120 |

The inability to reach 912 steps with a useful interval enclosure is a *wrapping and resolution failure of this algorithm*, not a mathematical finding that the invariant curves or normal contraction fail to exist.

## V.6 Why a global unweighted derivative bound does not suffice

For physical-domain states and the unchanged model parameters, simple analytic row and column estimates yield $\|DF\|_\infty<4.078$ and $\|DF\|_1<4.557$, hence $\|DF\|_2<4.32$. Therefore $\|DF^{912}\|_2<4.32^{912}$, approximately $10^{579.56}$. This is a legitimate conservative estimate from submultiplicativity but far too coarse to establish contraction; exact normal-product cancellations are discarded. This explains the need for rigorously verified moving normal frames and a nontrivial adapted norm.

## V.7 Mathematical decision and proof obligations

The target is a continuum inequality

$$
\sup_{j,\theta}\|\mathcal T_{j,\theta}^{(912)}\|_{\mathrm{normal}} < 1,
$$

on a specified invariant normal quotient, with control of the chart defects and true orbits. **This has not been verified.** The sampling result supplies no certified continuum supremum, and the true fiber decomposition is not yet established for exact invariant curves.

The necessary next calculations are (1) a validated all-angle moving-frame chart and frame-transport map; (2) affine-arithmetic or Taylor-model state tubes with short interval QR recentering; (3) a partition whose *computed upper* normal-product bound is below one in every angular cell; (4) a verified inverse of the complete gauge-fixed Fourier operator; and (5) interval residual and nonlinear constants $Y,Z_1,Z_2$ satisfying a negative radii polynomial. The existing mathematical claims remain partial.

## V.8 Implementation tests and provenance

The package includes numerical adaptive refinement, centered interval propagation, interval evaluation of local normal matrices, tangent transport diagnostics, endpoint/stepwise comparison, and plot generation. Commands to regenerate results are in `README_STAGE_R.md`. The original Stage Q result CSV files are retained as comparison-only input. Each diagnostic file explicitly distinguishes sampled numerical results from interval-enclosed quantities. No experimental claims are generated by these scripts.
