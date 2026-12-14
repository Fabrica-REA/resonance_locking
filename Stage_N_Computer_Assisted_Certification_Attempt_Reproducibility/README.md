# Stage N — Computer-assisted validation ATTEMPT for the 57 invariant-circle candidates

**Target:** *Delayed Dissipative Dynamics and Branching Instabilities in Fracture Systems: A Nonlinear Dynamical Framework* (Stages A–N, 2026).  
**Model:** the unchanged Stage-J/M 36-dimensional delayed map at `mu0=3.86`, `rIII=0.725`, `sIII=0.987`, and lags `(1,3,5)`.

## Scientifically important distinction

This package **does not prove the existence of exact invariant circles**. It proves conditional analytical properties of *explicit, frozen finite Fourier polynomial curves* and uses arbitrary-precision interval arithmetic to bound the one-step invariance defect at mesh nodes, then a conservative derivative inequality to extend the bound to all phases. The inverse bound of the linearized invariance operator, uniform normal splitting and Fourier-tail/functional-space proof are not available. Any use of the word *certified* must make that distinction explicit.

The model is a dimensionless theoretical surrogate. There is no additional experimental PMMA calibration in this stage.

## Verified output (all 57 candidates, binary-frozen coefficients)

- The normalized principal-plane curve projections have a strictly positive orientation cross-product (minimum conservative bound **1.04189258**), and a positive first-harmonic homotopy margin (**0.87446714**), establishing that each individual Fourier candidate is an embedded smooth circle; mutual disjointness of different candidates is not proved.
- Every fitted angular lift is an orientation-preserving circle diffeomorphism, with `min h'_j >= 0.8675430`.
- All Fourier approximants are within the physical activity/energy-allocation domain for every phase, by conservative analytic Fourier majorants evaluated with interval arithmetic (minimum activity `>=0.3134159`, maximum activity `<=0.9469834`, residual energy fraction `>=0.09474173`).
- All **3,648 nodes** (57 curves × 64 angles) were evaluated with `mpmath.iv`, 55 digits; maximum outward upper enclosure for any one-step coordinate defect `<=2.341871842e-6`.
- A conservative entire-circle bound, extending the interval nodes through analytic derivative majorants, is `max_j ||F(K_j)-K_(j+1)∘h_j||_inf <=0.052025822` (unscaled coordinate norm). This upper bound is much larger than the observed residual and is inadequate by itself for an invariant-circle existence proof.
- A finer **non-interval-verified** 4,096-node numerical/derivative bound is `<=0.000814775`. It is explicitly not proof-grade because floating-point nodal error was not enclosed at every node.
- A global derivative bound is `L_F<=4.075205` within the admissible domain; direct uncentered use for `F^57` yields only an unusably pessimistic estimate of order `10^34.78`.

The explicit full report with calculated bounds and failure conditions is `N_validated_checks.json` and the technical supplement's Appendix R.

## Files

* `candidate_57_curves.npz` — 57 × 33 × 36 Fourier coefficient arrays, angular-map coefficients, PCA frames and the fixed parameters. Treat the saved binary double values as the exact dyadic definitions of the finite Fourier polynomials being audited. The source map is reproduced under `base/stage_K/src/`.
* `stage_N_analysis.py` — numerical reconstruction and fine-grid *unvalidated* derivative bound (source arrays can be regenerated).
* `stage_N_interval.py` — interval nodal enclosures using `mpmath.iv` (works in batches); run `--nodes 64 --components 0,1,...`.
* `stage_N_interval_geometry.py` — interval analytic geometry, domain, derivative and conservative continuum bounds from 57 × 64 interval nodal output.
* `N_interval_nodes_all_57.csv` — combined 3,648-point result, one maximum bound per component; individual batch CSVs are also provided.
* `N_verified_candidate_geometry.csv` / `N_verified_coarse_defects.csv` — per-component interval geometry and analytic bounds.
* `N_mesh_defect_bounds.csv` — floating-point fine-grid result, **not a certificate**.
* `test_stage_N.py` — deterministic tests, including representative re-evaluations of interval nodes.
* `plot_stage_N.py` — figures generated from CSV outputs.
* `SHA256SUMS.txt` — archived source-data integrity checks.

## Environment and reproducibility

Python 3.11 or later, NumPy, SciPy, Numba, Pandas, Matplotlib, `mpmath` (interval module). Other bundled Stage-J map helper files have additional dependencies including JAX for some earlier experiments but Stage N does not call its normal-form routines. Optional: Pandoc, python-docx, LibreOffice to reproduce the Word document edits and rendering.

```bash
python test_stage_N.py
python stage_N_analysis.py            # Numerical reconstruction
python stage_N_interval.py --nodes 64 --components 0,1,2,3  # Repeat a batch
# To regenerate all 57 interval nodes, split into batches and combine each batch CSV
python stage_N_interval_geometry.py   # Requires combined 57-row interval nodal CSV
python plot_stage_N.py
```

The Stage N Word report contains editable OMML equations (source generation requires the Stage M Word manuscript and supplement). `build_stage_N_docs.py` reproduces the editing append, given those source DOCXs located in `/mnt/data` as named in the script.

## Proven hypotheses vs open problems

**Established here, for the stored finite-dimensional trigonometric polynomials:** individual embedded-circle topology, admissibility, prescribed angular-map monotonicity, interval nodal enclosures, and a conservative continuum bound for the invariance residual.

**Not established:** existence/uniqueness of exactly invariant circles under the original nonlinear map, certified pairwise disjointness, an invariant normal bundle, a radii-polynomial or Newton–Kantorovich contraction radius, uniform normal hyperbolicity, or a torus-breakdown route to chaos. Stage M's finite-sample normal contraction after 16 returns is insufficient to certify uniform domination.

## Relevant proof literature

- Rigorous computer-assisted application of KAM theory: a modern approach (2016), https://diposit.ub.edu/items/1a38915d-6fdf-470c-9a6a-9fd25c2063f4
- Computer-assisted proofs of existence of fiberwise hyperbolic invariant tori in quasi-periodic systems via Fourier methods, https://doi.org/10.3934/dcdsb.2024143
- Geometric proof for normally hyperbolic invariant manifolds, https://arxiv.org/abs/1503.03323
- RadiiPolynomial.jl documentation, https://olivierhnt.github.io/RadiiPolynomial.jl/stable/

These references are methodological precedents, **not** proofs of the present model.
