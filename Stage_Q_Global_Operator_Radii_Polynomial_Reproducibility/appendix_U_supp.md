# Appendix U — Stage Q: all-component local inverses and the unclosed global radii-polynomial test

## U.1 Exact computational inputs and scope

The Stage P order-64 Fourier coefficient arrays `P_candidate_q64.npz` were used without refitting or altering the parameters. Their arrays contain 57 candidate $K_j$ and $h_j$, each curve taking values in 36 dimensions. We used the original Numba state/tangent dynamics and fixed $\mu_0=3.86$, $r_{III}=0.725$, and mode delays $(1,3,5)$. The complete source is included in the reproducibility package; the candidate angles are defined by the local principal-component charts of Stages M and N.

Mathematical statements marked **interval verified** refer to finitely many explicitly frozen points, matrices, and the binary64 source coefficients interpreted as exact real numbers. Statements marked **sampled** use ordinary floating-point linear algebra and do not imply rigorous supremum bounds. A theorem of existence would need both a validated linear inverse and quantitative nonlinear control.

## U.2 The gauge-fixed invariance operator

For each component $j\in\mathbb Z/57\mathbb Z$, define

$$
\mathcal F_j(K,h)=F\circ K_j-K_{j+1}\circ h_j.
$$

The linearization is

$$
\mathcal L_j(\Delta K,\Delta h)=DF(K_j)\Delta K_j-\Delta K_{j+1}\circ h_j-(K'_{j+1}\circ h_j)\Delta h_j.
$$

The normal gauge $\langle\Delta K_j,t_j\rangle=0$ must be complemented by a consistent functional setting for the phase maps and a proof that the normal/tangential splitting persists near the candidate. The frozen normal derivative is

$$
B_j(\theta)=P_{j+1}(h_j(\theta))DF(K_j(\theta))P_j(\theta),\qquad P_j=I-t_jt_j^T.
$$

It induces $\mathcal T$ acting from the source normal bundle to the destination normal bundle. This operator includes shifts of component label and angle; it is not a block-diagonal operator of independent $36\times36$ matrices.

## U.3 Local interval matrix audit, all 57 labels

At $\theta=0$, compute $M_j=I-B_j(0)$ and a numeric inverse $A_j$. For each $j$ the script evaluates with mpmath interval arithmetic the elementwise exact-binary coefficient enclosure of $E_j=I-A_jM_j$. If $\|E_j\|_\infty<1$, the matrix inverse exists and

$$
\|M_j^{-1}\|_\infty\leq\frac{\|A_j\|_\infty}{1-\|E_j\|_\infty}.
$$

All 57 tests passed. The largest upper bound on $\|E_j\|_\infty$ was $1.39244\times10^{-14}$ and the largest upper bound on $\|M_j^{-1}\|_\infty$ was $36.6869$. The earlier Stage P three-component checks are a strict subset of this audit. **These tests are not a validation of the full operator $\mathcal L$:** they exclude all other angles, composition by $h_j$, the global component shift, the Fourier tail and the gauge-correction coupling.

## U.4 Verified pointwise failure of direct one-step contraction

At $j=43$, $\theta=0$, a fixed binary64 normal witness $u$ was selected by SVD and then reevaluated independently using interval arithmetic. The rigorous ratio for the frozen candidate and the fixed projector geometry was enclosed by

$$
2.4189082833172524<\|B_{43}(0)u\|_2/\|u\|_2<2.4189082833172551.
$$

Thus the unweighted normal-section transfer $\mathcal T$ cannot be a one-step contraction. Taking the identity preconditioner for the simplified normal equation $L=I-\mathcal T$ gives $\|I-L\|=\|\mathcal T\|>1$, so a one-step identity-preconditioned radii-polynomial bound cannot pass the usual sufficient contraction test. **This says nothing about a different multistep or nontrivial preconditioner.**

## U.5 Compiled multireturn tangent audit

The compiled map tangent was applied directly to $36\times36$ matrices along the exact model trajectories. For each of the 57 component labels and 16 equispaced starting angles, we evaluated projected gains after 1, 57, 114, 228, 456 and 912 steps. Destination angles were recomputed from the fixed original PCA chart, so the tangent normal projectors are evaluated on the known candidate curve. The largest manifold drift over the trajectories was below $1.61\times10^{-13}$, permitting a sensitive numerical comparison with the frozen geometry.

| Iterations | Maximum sampled gain | Minimum sampled gain |
|--:|--:|--:|
| 1 | 2.439544 | 1.262506 |
| 57 | 3.174707 | 1.222758 |
| 114 | 2.848251 | 1.131237 |
| 228 | 2.442077 | 0.956523 |
| 456 | 1.753392 | 0.693667 |
| 912 | 0.881060 | 0.349451 |

The earlier Stage P screen of only six starts reported a smaller maximum at step 912. The expanded audit raises that maximum to approximately $0.88106$: the long-time contraction margin is therefore **weaker** than implied by the earlier six-path result. Sampling cannot rule out angular regions with gain at or above one. The estimate is an observation about a finite collection of initial phases, not a validated bound on the cocycle operator norm.

## U.6 Conditional multistep construction

Let $X$ be a Banach space of continuous normal sections over the 57 candidate curves, with a norm and operator domains specified so that $\mathcal T:X\to X$ is bounded. Suppose a rigorous interval cocycle analysis establishes $\|\mathcal T^N\|\leq c<1$ for some integer $N$. Then

$$
I-\mathcal T^N=(I-\mathcal T)\sum_{k=0}^{N-1}\mathcal T^k.
$$

The Neumann series in $\mathcal T^N$ converges, proving $I-\mathcal T$ invertible and giving

$$
(I-\mathcal T)^{-1}=\sum_{k=0}^{N-1}\mathcal T^k\sum_{m=0}^{\infty}(\mathcal T^N)^m.
$$

This algebraic proposition is unconditional as a statement about bounded operators satisfying its hypotheses. Its **application to Stage Q is conditional** because no all-angle interval upper bound on $\|\mathcal T^{912}\|$ has been established. Normal hyperbolicity of an exact invariant circle would require, additionally, tangential-vs-normal domination and existence of the exact circle.

## U.7 Why the radii-polynomial existence test is not closed

In a suitable Banach algebra of weighted Fourier coefficients, an approximate inverse $A$ for the full phase-gauge operator should yield explicit verified numbers

$$
Y=\|A\mathcal F(\bar x)\|,\quad Z_1=\|I-AD\mathcal F(\bar x)\|,\quad Z_2\geq\tfrac12\sup_{\|u\|\leq r}\|A D^2\mathcal F(\bar x+u)\|.
$$

Then one seeks an $r>0$ with $p(r)=Y+(Z_1-1)r+Z_2r^2<0$, subject to the theorem's precise norm and Lipschitz conventions. Stage P provides an interval tail for the frozen residual Fourier coefficients beyond order 128, approximately $9.335\times10^{-16}$, but this does **not** provide $Y$, which requires the operator inverse and the verified low modes. No interval upper bound for the full defect $Z_1$, nor a nonlinear bound $Z_2$, is available. Consequently no numerical value of $p(r)$ can legitimately be certified as negative. Giving unvalidated values for those constants would falsely assert a proof.

## U.8 Reproducible numerical and interval inputs

New scripts: `run_stage_Q.py` verifies all 57 local matrices and computes the float64 57-by-16 one-step angular grid; `verify_expansive_witness.py` produces a directed-interval witness of one-step expansion; `run_cocycle_fast_Q.py` tests 16 angular starts per component for 912 iterations using Numba-compiled tangent propagation; `make_figures.py` renders the diagnostic figures. The package contains the unmodified Stage P candidate arrays and implementation sources, all new CSV/JSON results, checksums, and a lightweight regression test.

For independent execution use Python 3.11+ with NumPy, SciPy, Numba, mpmath and pandas. The interval local matrix check consumes about 20 seconds on the present environment; the compiled cocycle scan is substantially faster. This is a numerical exploration with partial interval certification, **not** a complete computer-assisted existence proof.

## U.9 Explicit remaining proof obligations

Before claiming exact invariant circles, the following distinct mathematical tasks remain: (i) an interval cover for all component labels and the complete angular circle, including dependency-controlled normal cocycle products and the induced phase maps; (ii) a genuinely verified inverse or graph-transform construction for the entire phase-gauge operator; (iii) explicit weighted-Fourier low-mode and tail bounds compatible with that inverse; (iv) interval second-derivative bounds within a specified ball; (v) a strict negative radii polynomial; and (vi) domination of normal over tangential behavior for the resulting exact invariant splitting. These tasks are logically independent of calibration to time-resolved fracture measurements.
