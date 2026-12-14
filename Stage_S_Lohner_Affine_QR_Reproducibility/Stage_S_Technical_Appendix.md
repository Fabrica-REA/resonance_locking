### Appendix W — Affine Lohner construction, interval QR, executable checks and incomplete global certificate

#### W.1 Provenance and the exact discrete map

This appendix freezes the 36-state map $F$ and its analytic tangent action from Stage I, as nested in the Stage-R source package. No constitutive parameters were changed: $\mu_0=3.86$, $r_{III}=0.725$, anisotropic modal scale $(1,1.005,0.987)$, and integer delays $(1,3,5)$. The data $K_j$ and $h_j$ are the 57 real Fourier polynomial charts of order 64 reconstructed in Stage P. Each real state contains the current six variables and five preceding delayed six-vectors. The same $\mathrm{softmax}$ energetic fractions and bounded modal activity equations are used as in Stages I–R. No material constants or experimental measurements were added.

The generalized Lohner objective concerns reachable sets, not the mere numerical integration of one trajectory. For each starting component $j$ choose a real angular center $\theta_c$, a semiradius $h$, and an initial set $\mathcal X_0=K_j([\theta_c-h,\theta_c+h])$. The Fourier polynomial has a global componentwise bound on $|K_j''|$; Taylor's theorem yields the initial affine enclosure

$$
K_j(\theta_c+\delta)=K_j(\theta_c)+K_j'(\theta_c)\delta+e_0(\delta),\qquad |e_0|\le\tfrac12 h^2 B_{2,j},\quad |\delta|\leq h.
$$

Interval evaluation of Fourier values and first derivatives at the frozen binary center validates the floating-point center/derivative reserves. All computations concern the explicitly defined finite Fourier input; the exact invariant circle is not assumed to exist.

#### W.2 Affine generator update and why it reduces wrapping

Write the enclosure in generator form with $m_n$ independent error symbols:

$$
\mathcal X_n=c_n+a_n[-h,h]+G_n[-1,1]^{m_n},\qquad
s_n=|a_n|h+|G_n|\mathbf 1.
$$

The function $F$ is differentiable on the physically admissible open neighborhood. With nominal $J_n=DF(c_n)$, for any $x\in\mathcal X_n$ the mean-value theorem gives

$$
F(x)-F(c_n)=J_n(x-c_n)+r_n(x),\qquad
|r_n(x)|\le B_n s_n,
$$

where $(B_n)_{ik}$ encloses $\sup_{z\in[c_n-s_n,c_n+s_n]}|(DF(z)-J_n)_{ik}|$. $B_n$ is formed from the outward interval analytic Jacobian; lag-shift rows are exact and have zero nonlinear remainder. One then takes

$$
c_{n+1}=F(c_n),\qquad a_{n+1}=J_na_n,\qquad
G_{n+1}=\bigl[J_nG_n\;\;\operatorname{diag}(B_ns_n+\rho_{n+1})\bigr],
$$

where $\rho_{n+1}$ bounds center and matrix-product rounding. A rigorous implementation must enclose every floating matrix product and exponential in the exact map; the delivered prototype relies on explicit conservative IEEE-754 allowances and independently audited selected computations, but not on a proof of every allowance in the full run. Accordingly the 912-step outputs are described as *interval-assisted affine inclusions under the documented floating-roundoff budget*, not as a formally certified proof.

The wrapping advantage is that the multiplication $J_nG_n$ keeps all generator correlations. Bounding the matrix by a coordinate box at every step would replace it by $\operatorname{diag}(|J_nG_n|\mathbf1)$ and can irreversibly inflate the set, even if the underlying product is contracting.

#### W.3 Moving QR frame, compression and inverse defect

After $p$ iterations (tested $p=16,57$) the generator count would otherwise be $m_{n+p}=m_n+36p$. The code constructs an orthogonalizing matrix $Q$ from the distinguished angular direction and the generator covariance; this frame is then refined by a binary64 QR factorization. With $\|I-Q^TQ\|_\infty\leq\epsilon<1$,

$$
Q^{-1}=(Q^TQ)^{-1}Q^T,\qquad
\|Q^{-1}-Q^T\|_\infty\leq\frac{\epsilon}{1-\epsilon}\|Q^T\|_\infty.
$$

For a generator matrix $G$, calculate the row radii $r_i=\sum_k|(Q^TG)_{ik}|+\eta\max_i\sum_k|G_{ik}|+\rho_i^{\mathrm{QR}}$, with $\eta=\epsilon\|Q^T\|_\infty/(1-\epsilon)$. Replacing $G$ by $Q\operatorname{diag}(r)$ preserves an outer enclosure if these bounds are outward and all roundoff terms are accounted for. A full verified QR implementation could compute $[Q]$ and $[Q^{-1}]$ by interval Gram–Schmidt or a verified inverse of the binary64 $Q$; selected interval audits in the present stage validate the same algebra for recorded matrices.

**Numerical detail:** at depth 12 and component 20, QR every 57 iterations retains 36 generators and produces a final coordinate semiradius of $7.47\times10^{-6}$, close to the $7.43\times10^{-6}$ of the uncompressed affine representation (32,868 generators). QR every 16 iterations is more costly in enclosure width ($1.22\times10^{-5}$), illustrating that more frequent reconditioning is not necessarily tighter. For depth 8 the 57-step strategy succeeds in representative components; depth 6 fails in the four representative components tested, showing that the angular cells cannot be enlarged without limit.

#### W.4 Interval QR audits on points, tubes and the actual compression frames

Using `mpmath.iv` at 50–55 decimal digits, exact binary representations of each recorded $Q$ and $R$ are evaluated. On component 20 at steps 1, 57, 456 and 912, the interval upper bound for $\|I-Q^TQ\|_\infty$ is at most $4.151\times10^{-15}$, and the bound for $\|[J(c)]Q-QR\|_\infty$ is at most $3.613\times10^{-15}$. Replacing the point Jacobian by $[J(\mathcal X)]$ on the affine angular tube increases the largest corresponding interval residual to $1.331\times10^{-4}$, a real uncertainty arising from all states inside the angular cell.

Nine *actual generator-compression* QR matrices (components 0, 20 and 29; compression steps 57, 456 and 912) were independently checked. The maximum interval bound for $\|I-Q^TQ\|_\infty$ is $3.924\times10^{-15}$, thus each recorded binary64 $Q$ is nonsingular. The code's conservative a priori orthogonality bound was no larger than $1.132\times10^{-13}$ in these tests, and the explicit product-roundoff reserve exceeded the computed standard IEEE-754 dot-product rounding bound. These are **nine matrices**, not all 912 compression frames of the 57-component scan, and the bound on matrix products is conditional on the standard IEEE floating-point model.

#### W.5 Tests and negative controls

At fixed depth 12, one angular cell per component was propagated through 912 steps for all 57 components. All runs used $p=57$; final semiradii were between $5.408\times10^{-6}$ and $8.828\times10^{-6}$. The maximum recorded conservative orthogonality estimate was approximately $1.14\times10^{-13}$, substantially below the nonsingularity threshold. The source file `S_all57_affine_912.csv` records each component, center, step count, error radius and reconditioning count.

The centered interval box from Stage R reached the width stopping criterion of $0.5$ at iteration 46 at depth 12, while the affine representation completed all 912 iterations. An excessively aggressive approach that converted the affine remainder into independent boxes after each QR step failed near iteration 88 at depth 24; it is retained as a negative methodological control. For three components, 11 angular sample points per component and checkpoints 0, 1, 57, 228, 456 and 912 were used to compare independently iterated nonlinear trajectories against the predicted enclosure. All sampled points lay inside, but this check cannot replace interval arithmetic.

#### W.6 Geometric and mathematical limits

An interval enclosure of $F^{912}(K_j(I))$ is a statement about one-dimensional *reachable state sets*, not the normal transfer of arbitrary 35-dimensional perturbations. A verified bound for the normal cocycle would require an enclosure of the full matrix product $DF^{912}$ as a $36\times36$ affine or Taylor matrix set and validated tangent and normal projectors. Moreover, the $K_j$ used as initial charts are not yet proved to be exactly invariant. The 57 angular cells do not cover $57$ copies of $S^1$: at depth 12, a uniform covering would require about $65,536$ cells per component, or approximately $3.7$ million cells before exploiting adaptivity. The current prototype makes no such global claim.

Further requirements include: strict directed-rounding proof for all generator products and nonlinear remainder calculations; interval certificates for all QR-compression frames or a general a priori error theorem; validated evolution of the $36\times36$ tangent matrix and its normal projection; an adaptive full angular cover using reduced-order Taylor models; and a posteriori existence analysis of invariant curves followed by a radii-polynomial verification. No negativity of $Y+(Z_1-1)r+Z_2r^2$ has been certified.

#### W.7 Reproducible code organization

`stage_S_lohner.py` is the intentionally unsuccessful QR-at-every-step error-box method. `stage_S_affine.py` is the affine generator propagation and periodic compression. `stage_S_scan.py` runs one prescribed cell per component. `stage_S_interval_qr.py` validates selected point-state and entire-cell Jacobian QR residuals. `stage_S_compression_qr_check.py` validates selected actual generator frames. `stage_S_initial_interval.py` audits Fourier initial centers and derivatives. `stage_S_sample_validation.py` performs independent trajectory sampling. `stage_S_figures.py` reconstructs the graphs. All programs import the original frozen 36-state source and q64 candidate from the included `source_Q/srcP/`. The Python scripts use NumPy, Numba, SciPy, pandas, and mpmath. No external material data are loaded.

The approach follows the anti-wrapping methodology associated with Lohner and its later $C^1$ and delayed-equation adaptations. In particular, Zgliczynski's $C^1$-Lohner algorithm separates the transport of existing uncertainty from newly generated local errors, while Szczelina and Zgliczynski's high-order work develops moving-frame representations for several delays. The present code is a discrete-map implementation for the *proposed model*, not a replication of the rigorous existence results of those independent publications.
