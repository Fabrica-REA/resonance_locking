### 7.19 Stage S — Moving-frame affine Lohner enclosure and interval-audited QR reconditioning

**Scope and scientific decision.** Stage S addresses the wrapping obstruction identified in Stage R without changing the 36-dimensional delayed dissipative map, its parameters (global gain 3.86, mode-III memory weight 0.725, delays 1, 3 and 5), or the 57 candidate Fourier charts of order 64. The objective is a usable enclosure over 912 iterations, followed by checks on moving coordinate frames. We implemented a Lohner-type affine generator method, a periodically reconditioned QR representation, and interval audits of selected QR factors and nonlinear Jacobians. All 57 *selected angular cells* can be carried through 912 steps with narrow state-coordinate tubes. This is a substantial improvement over rectangular interval propagation, but it is **not** a rigorous all-angle normal-hyperbolicity theorem: only one small angular cell was treated per component, and the derivative cocycle and the full floating-point error budget remain to be globally certified.

#### 7.19.1 Affine state enclosure

Let $F:\mathbb R^{36}\to\mathbb R^{36}$ be the exact delayed discrete map and $K_j(\theta)$ the frozen 64-mode Fourier approximation of the $j$th component, $j=0,\ldots,56$. In an angular cell $I=[\theta_c-h,\theta_c+h]$, represent a reachable set by a center, a distinguished angular perturbation, and independently transported affine-noise generators:

$$
\mathcal X_n\subset c_n+a_n[-h,h]+G_n[-1,1]^{m_n},\qquad s_n=|a_n|h+|G_n|\mathbf 1.
$$

Here $c_n\in\mathbb R^{36}$, $a_n\in\mathbb R^{36}$, and $G_n\in\mathbb R^{36\times m_n}$. At each iteration the center and distinguished derivative follow the nominal map and its analytic Jacobian, $c_{n+1}=F(c_n)$ and $a_{n+1}=J_na_n$, $J_n=DF(c_n)$. Instead of immediately enclosing $J_nG_n$ in a box, all affine generators are transported as a matrix; new independent columns absorb nonlinear and floating-point remainders:

$$
G_{n+1}=\left[J_nG_n\;\;\operatorname{diag}(\varepsilon_{n+1})\right],\qquad
(\varepsilon_{n+1})_i\ge\sum_{k=1}^{36}(B_n)_{ik}(s_n)_k+(\rho_{n+1})_i.
$$

Here $(B_n)_{ik}$ is an interval upper bound on $|DF(z)-J_n|_{ik}$ for states $z$ in the current tube. The nonlinear remainder is bounded using an outward interval Jacobian of the *actual map*. Interval point evaluations also bound the difference between $F(c_n)$ and its floating-point center. This separates geometry of the initial one-dimensional uncertainty from the newly generated nonlinear uncertainty, avoiding premature wrapping. The chosen float roundoff reserves are deliberately conservative but have not yet been validated as an end-to-end directed-rounding certificate.

#### 7.19.2 QR reconditioning of generators and interval audits

Without compression the generator count grows by 36 per iteration. Every $p$ iterations we choose an approximate orthogonal frame $Q_n$ by QR, preserving the transported angular direction, and enclose the pre-compression zonotope in a new 36-generator frame. With $E_n=I-Q_n^TQ_n$ and a bound $\|E_n\|_\infty\leq\epsilon_n<1$, the frame is invertible and

$$
\|Q_n^{-1}-Q_n^T\|_\infty\leq
\frac{\epsilon_n}{1-\epsilon_n}\,\|Q_n^T\|_\infty.
$$

Thus, after adding allowances for the inverse defect and finite-precision products, the columns of $G_n$ can be replaced by $Q_n\operatorname{diag}(r_n)$, where $r_n$ bounds the absolute row sums of $Q_n^{-1}G_n$. This is an outer-approximation operation, not an identity. A separate interval-QR audit checks $I-Q^TQ$ and $JQ-QR$ for exact binary64 entries of the recorded frames. Interval QR calculations were carried out both at point states and over four state tubes. They verify the specified matrices only, not the entire 912-step angular family.

#### 7.19.3 Comparative performance and 57-component screening

For component 20 at $\theta_c=0.441786466911$, the initial angular semiradius is $h\simeq4.7937\times10^{-5}$ for subdivision depth 12. The centered interval-box method from Stage R becomes unusably wide at step 46 (largest coordinate width $\approx0.641$). An initial scheme that converted the affine error into independent QR boxes after *every* step also failed at step 88 for a much thinner initial angular cell (depth 24). Retaining correlated generators changes the result. The depth-12 affine runs all reach step 912:

| Representation, component 20 | Iterations reached | Final largest coordinate semiradius | Generator columns at end |
|:--|--:|--:|--:|
| Centered interval boxes (Stage R) | 46 | width 0.641; failed | 36 |
| Affine generators, no compression | 912 | $7.43\times10^{-6}$ | 32,868 |
| Affine generators, QR every 16 steps | 912 | $1.22\times10^{-5}$ | 36 |
| Affine generators, QR every 57 steps | 912 | $7.47\times10^{-6}$ | 36 |

The 57-step reconditioning interval matches one complete permutation cycle of the candidate components. Across **57 components**, one fixed angular cell was selected for each component, with $\theta_j=(0.441786466911+0.113j)\bmod2\pi$ and depth 12. All 57 completed 912 map evaluations with QR every 57 steps. Final largest state-coordinate semiradii range from $5.408\times10^{-6}$ to $8.828\times10^{-6}$ (average $6.981\times10^{-6}$). Those 57 cells do **not** cover their full circles: each is only a thin neighborhood of one angle.

#### 7.19.4 Independent checks of the interval and QR arithmetic

Directed interval Fourier evaluations at 55-digit precision were performed for all 57 center values and derivatives, interpreting binary64 coefficients as exact inputs. The largest observed center mismatch against the floating Fourier evaluation is below $5.81\times10^{-16}$, and the corresponding derivative mismatch is below $1.61\times10^{-16}$; both fit inside the initial $5\times10^{-14}$ reserve. Three further diagnostics were performed. First, in three components (0, 20 and 29), 11 independent angular points were propagated for 912 steps and compared with the predicted affine tubes at six checkpoints; all tested samples lay inside their componentwise inclusions. This is a consistency check rather than a proof. Second, nine *actual generator-compression QR matrices* were checked by outward interval arithmetic: the largest interval bound for $\|I-Q^TQ\|_\infty$ was $3.93\times10^{-15}$. Third, four transported-Jacobian QR factorizations were tested on frozen point states and corresponding entire angular tubes. The pointwise decomposition defect was below $3.62\times10^{-15}$; the largest tube-dependent interval $\|[J]Q-QR\|_\infty$ bound was $1.331\times10^{-4}$, correctly reflecting uncertainty in the Jacobian over the cell. All are local audits, not a certificate for every frame.

#### 7.19.5 Limits of the result and next mathematical task

The method demonstrates that loss of interval usefulness at step 45–120 in Stage R was largely a **representation failure**, not evidence of dynamical divergence. It provides a constructive path to propagate narrow angular-cell state sets to 912 steps using a 36-dimensional affine representation and periodic moving-frame QR. Nevertheless, small state-tube widths are **not** upper bounds for the full 35-dimensional normal derivative cocycle. They do not establish the desired inequality

$$
\max_{0\le j\le56,\,\theta\in S^1}
\bigl\|\mathcal T^{(912)}_{j,\theta}\bigr\|<1.
$$

The next certification must apply the same anti-wrapping representation to the **$36\times36$ variational matrix**, track the perturbation of tangential and normal projectors over a complete adaptive angular cover, verify every numerical rounding allowance and QR reconditioning, and quantify the discrepancy between approximate and exact invariant curves. At depth 12, a uniform cover based on the tested width would involve approximately 65,536 cells per component, or 3.7 million cells across 57 components, before adaptive refinement; a less conservative adaptive continuation and derivative-based enclosure will be essential. No all-angle normal contraction, Banach-space inverse, radii-polynomial negativity, or experimental fracture confirmation is claimed by Stage S.
