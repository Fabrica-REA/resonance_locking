# Stage P — High-order Fourier reconstruction and local validated normal preconditioning

**Target**: *Delayed Dissipative Dynamics and Branching Instabilities in Fracture Systems: A Nonlinear Dynamical Framework*.

## Scientific scope

The exact **phenomenological** 36-state delayed dissipative map from prior Stage G/J/O is reused, with independent modal delays (1,3,5), global gain μ0=3.86 and relative memory rIII=0.725. The previously published Stage N 57-component angular charts are frozen. There is **no fitting to synchronized physical fracture measurements**, no demonstration of the three global routes to chaos, and **no certified Banach-space inverse or invariant-circle existence theorem**.

### Positive results

1. **High-order Fourier geometry**: refit 57 components from 114,000 iterated states (seed 451); q=16, 40, 64 harmonics with independent-angle residual tests (512 angles/component) and 20% in-orbit holdout. RMS invariance residuals 2.304e-7, 1.618e-11 and 3.690e-15, respectively. With q=64 the residual approaches binary64 roundoff and therefore requires rigorous numerical analysis.
2. **Independent orbit**: 57,000 states from another initial condition (seed 815), with 41-position cyclic component relabeling, matched the q=64 geometry with median normalized residual approximately 1.49e-14. This is *within-model* replication, not independent experimental validation.
3. **Interval analytic-strip tail of the explicit residual**: For exact binary64 polynomial inputs interpreted as exact real coefficients, mpmath.iv at 48 decimal digits verifies analyticity on |Im θ| ≤ 0.3 and derives Mρ < 7.761, excluding softmax denominator zeros there. Thus the two-sided Fourier coefficient tail beyond mode 128 is bounded by 9.335e-16. This is **only** the tail beyond the chosen Fourier cutoff; low-frequency norm control and the global inverse still need proof.
4. **Node-local 36×36 normal block inverse checks**: At three fixed component points j=0,13,29 and θ=0, interval residual defects for the frozen-phase matrix M_j = I−Pnext DF Pj are under 5.67e-15. By the Banach inverse lemma the three *finite matrices* are invertible; upper inverse ∞-norms are reported in `P_interval_normal_blocks.csv`. This is **NOT** the inverse of the functional Fourier–Newton operator, and projectors are held fixed as binary64 rational inputs.
5. **Nonnormal sampled cocycles**: Six initial points show transient normal amplification but projected singular norms after 912 iterations below 0.5. This is not a uniform normal hyperbolicity bound.

### Open theorem conditions

- Globally (all 57 components, all angles), certify inverse of the full gauge-fixed Fourier–Newton operator, including phase transport, all Fourier modes and any cokernel issues.
- Establish a normally hyperbolic invariant splitting and a uniform domination/contraction bound with interval arithmetic.
- Validate the low-frequency invariance residual and nonlinear derivative Lipschitz estimates in a weighted analytic Fourier algebra.
- Obtain a strictly negative radii polynomial or another quantitative a posteriori theorem hypothesis.

## Reproduction

Requirements: Python 3.11+, numpy, scipy, pandas, numba, mpmath, matplotlib, python-docx, pandoc (for Word editing); tested in the current environment with NumPy 2.3.5, SciPy 1.17.0, mpmath 1.3.0.

From this directory:

```
python test_stage_P.py
python P_highorder_fit.py        # re-simulates 114000 iterates and regenerates q16/q40/q64 NPZ + CSV
python P_independent_seed.py    # re-simulates independent seed815 orbit and cyclic matching
python P_interval_strip_tail.py # recalculates interval analytic-strip envelope for q64, rho=0.3
python P_normal_blocks.py      # numerical frozen local normal blocks
python P_interval_normal_inverse.py # interval residual and inverse upper bounds for j=0,13,29
python P_normal_cocycle.py     # sampled normal singular values
python P_figures.py            # creates 3 publication plots
```

`P_analytic_tail.py` is only a *preliminary nonvalidated floating-point strip-width screen*; **do not cite it as interval certification**. `P_interval_strip_tail.py` is the interval-verified rho=0.3 result. Parameterization arrays and all tables are included. Source under `base/stage_K/src` is the Stage G/J/I original model and update rules; `stage_N_analysis.py` and `fourier_M.py` provide fixed angle charts. Earlier Stage O scripts and outputs are also included for comparison.

## Files of interest

- `P_high_order_summary.csv`, `P_holdout_curves.csv`, `P_phase_monotonicity.csv`, `P_independent_seed_validation.csv`.
- `P_interval_strip_tail.json`, `P_interval_strip_components.csv`.
- `P_interval_normal_blocks.csv`, `P_normal_cocycle.csv`.
- `P_candidate_q16.npz`, `P_candidate_q40.npz`, `P_candidate_q64.npz` (explicit finite polynomial coefficients, not validated invariant objects).
- `Figure_P1_highorder.png`, `Figure_P2_tail.png`, `Figure_P3_normal.png`.
- `SHA256SUMS_STAGE_P.txt` (checksums).

## Related literature

Haro and de la Llave (2006), *Journal of Differential Equations* 228, 530–579, parameterization method and a posteriori results. Figueras, Gameiro, Lessard and de la Llave (2017), *SIAM Journal on Applied Dynamical Systems*, doi:10.1137/16M1073777, computational verification in Banach spaces. These methods require more than an extremely small residual.
