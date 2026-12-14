# Stage O — Gauge-fixed Fourier–Newton operator and attempted computer-assisted validation

**Target manuscript:** Delayed Dissipative Dynamics and Branching Instabilities in Fracture Systems: A Nonlinear Dynamical Framework.

## Scientific status

The exact 36-state *phenomenological* map of Stage G/J and the 57 Fourier candidates of Stage N were recovered from the archived research package. We implemented the full Fréchet derivative of the cyclic invariance operator, its adjoint, gauge fixing and regularized numerical Newton corrections. The code tests the geometry of the approximants and computes out-of-grid residuals. **No validated inverse or existence proof was obtained.** The data are not experimental PMMA measurements.

This investigation revealed a critical failed test: square 33-node collocation decreased nodal RMS residual from ~2.293e-7 to ~3.488e-10, yet the off-grid RMS increased from ~2.305e-7 to ~3.278e-7. This is a spectral-resolution/aliasing failure. An oversampled 65-node scheme with 16 retained correction harmonics improved independently sampled RMS to ~1.259e-7, but LSMR hit the maximum iteration count and the augmented residual remained ~0.584 of the right-hand-side norm. Approximately 73.4% of the initial residual energy is in Fourier modes 17–32, excluded from the original 16-mode representation.

## Mathematical formulation

For components j modulo 57:

    R_j(K,h)(theta) = F(K_j(theta)) - K_{j+1}(h_j(theta)).

The derivative on a correction (deltaK, deltah) is

    DR_j = DF(K_j) deltaK_j - deltaK_{j+1} o h_j - K'_{j+1}(h_j) deltah_j.

The collocation phase condition is

    <deltaK_j(theta), K'_j(theta)/||K'_j(theta)||> = 0.

A conceptual regularized finite-dimensional inverse is A_lambda = (L*L+lambda^2 W*W)^(-1)L*, where L includes the residual and gauge equations. The LSMR iterative solve is **not a certified computation of A_lambda**. For a radii-polynomial theorem we still need a validated Banach-space inverse, nonlinear derivative bound, range/cokernel compatibility, exact continuum residual bounds after correction, and normal domination.

## Inputs

- `candidate_57_curves.npz`: 57 frozen Fourier 16-harmonic coefficients and angular map coefficients, from Stage N.
- `base/stage_K/src/`: original 36D map and its analytic tangent implementation from previous stages.
- `stage_N_analysis.py`, `stage_N_interval.py`, `fourier_M.py`: utilities from the previous archived package.

## Environment

Python 3.11 or later; numpy, scipy, pandas, numba, mpmath, matplotlib. To rebuild the Word manuscripts, also install `python-docx`, `pandoc` and a Word-compatible renderer.

## Reproducing

1. `python test_stage_O.py` — adjoint and directional derivative checks.
2. `python stage_O_newton.py` — square-collocation experiments with 3 and 5 nodes.
3. `python -c "from stage_O_newton import newton; print(newton(33,maxiter=1300)[0])"` — square 33-node test.
4. `python stage_O_offgrid.py` — independent-angle check of the 33-node correction and corresponding failure example.
5. `python -c "from stage_O_oversampled import run; print(run(q=16,nobs=65,maxiter=900,reg=.001))"` — oversampled Fourier-Newton correction (generates `O_oversampled_q16.npz`).
6. `python stage_O_diagnostics.py` — residual spectrum and figures.
7. Optional: `python -c "from stage_N_interval import one_node,frozen; ..."` — interval nodal spot-checks; a sample is in `O_interval_nodes_sample.csv`.

Uncertified `O_oversampled_q16.npz` contains the **numerically corrected candidate**, not a mathematically verified invariant manifold. All figures and tables distinguish validated statements about finite approximating polynomials from a not-yet-established existence theorem.

## Known limitations and next test

- Oversampled q=16 does not resolve the dominant higher harmonics 17–32 of the invariance defect.
- The solver has not converged to its requested linear tolerance.
- No rigorous full-circle interval residual or operator inverse bound has been obtained for the corrected candidate.
- The Stage-N conservative continuum bound ~0.0520 concerns the *previous frozen approximant*, not the newly corrected candidate.
- Extend the *candidate itself* to 40–64 Fourier harmonics and de-alias the residual, with interval verified normal-bundle preconditioning before attempting a radii-polynomial theorem.
