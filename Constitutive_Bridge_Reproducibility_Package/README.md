# Constitutive Bridge — reproducibility package (15 November 2026)

This is a **phenomenological, dimensionless** model; it is NOT calibrated to experimental crack-tip trajectories. The package implements a bounded, three-activity / four-channel power-allocation model with finite discrete memory.

## Source model and precise scope

- Source studies: author's Artigo 2 (delayed PMDE I–II–III), Artigo 6 (competing dissipative channels), Artigo 7 (convex-memory spectral family).
- Primary new mathematical check: [0,1]^3 x allocation simplex is forward invariant when histories are admissible, W is nonnegative and row-stochastic, mu0 in [0,4], and r, gamma and alpha in [0,1].
- The scalar Artigo-7 characteristic polynomial is recovered exactly for gamma=0, W=I; this limit has *no backaction of energy partition on activities*.
- The p_i variables are allocated power shares. The a_i variables are normalized fracture-mode **activities**. They are **not** exchangeable.
- Different modal delays (0,1,2) of the earlier Artigo 2 have NOT been restored in this controlled single-m verification; this is an open extension.

## Environment

- Python >= 3.10 (tested with Python 3.13)
- numpy, scipy, pandas, matplotlib
- Optional: `OPENBLAS_NUM_THREADS=1` for deterministic small-matrix behavior.

Install: `python -m pip install -r requirements.txt`

Run in this folder:

    python bridge_experiment.py
    python extended_checks.py

The CSV files in this package are the outputs of those scripts. The scripts use a fixed seed (913 for invariance, 17 for example trajectories) and no external data downloads.

## Main predictions (not experimental measurements)

At m=1, r=0.7, alpha=0.28, W=(1-eps) I + eps 11^T/3, eps=0.06, U_0=2, U_i=3.5 a_i, T=1:

- gamma=0: first complex-unit crossing mu0=3.428571
- gamma=0.2: first complex-unit crossing mu0=3.633160
- gamma=0.5: first complex-unit crossing mu0=3.990406

The critical angles and radial crossing derivatives are in `crossing_transversality.csv`. The spectral crossing is not, by itself, a nonlinear Neimark–Sacker theorem.

## Independent checks

- Comparison of the exact augmented tangent matrix with centered finite differences: maximum |difference| < 1.3e-10.
- gamma=0, W=I spectral reductions agree with the scalar convex-memory roots within 5e-16.
- 64 samples, each 1100 iterations long, exhibit no violations of cube or simplex bounds; analytical invariance does not depend on these finite scans.
- Full 6(m+1)-dimensional state is used for the Jacobian; no improper reduction to a 3x3 matrix.
- At the one-step complex-unit boundary the correct formula is `cos(theta)=-(1-r)/(2*r)`. One boxed equation on page 23 of the Artigo-7 source omitted this negative sign even though the preceding line and page 2 had the correct sign.

## Outstanding tasks

1. Derive or independently calibrate U_i(a), gamma_i, mu_i(G,Gamma), and alpha_i from measured observables.
2. Restore independent delays per mode/channel and test normal-form nondegeneracy and rotation numbers.
3. Fit held-out, synchronized v(t), G(t), crack-area production and microbranch events; benchmark against no-delay alternatives.
4. Obtain author-led scientific and code review before external journal submission.

Disclosure: OpenAI ChatGPT assisted coding, analysis, derivations, and drafting. This package is provided for independent reproducibility checks, not independently peer reviewed.
