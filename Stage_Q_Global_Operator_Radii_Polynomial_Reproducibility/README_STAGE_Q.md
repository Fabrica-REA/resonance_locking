# Stage Q — Global operator audit and radii-polynomial decision

Scope: frozen Stage P order-64 candidate curves and the same 36-dimensional delayed dissipative map. This is a computational investigation with **partial interval proofs**, NOT an exact invariant-circle existence theorem.

## Principal findings

- Local inverses: 57/57 frozen normal `36x36` blocks at theta=0 were verified with mpmath interval arithmetic. Largest interval inverse defect: 1.3924393136978319e-14; largest verified upper bound on the matrix inverse infinity norm: 36.68689157775968.
- Interval witness: normal expansion ratio at (j=43, theta=0) is in (2.4189082833172524, 2.4189082833172551). This proves that the direct one-step Neumann contraction approach fails in the fixed Euclidean normal norm.
- Sampled long-return tangent transport: 57 components times 16 angular starts = 912 starts. Maximum sampled normal gain at 912 steps: 0.881060; NOT an interval uniform bound.
- Radii polynomial: **NO CERTIFICATE**, because no validated global gauge-fixed inverse, no all-angle uniform cocycle bound, and no fully verified Y, Z1, Z2.

## Commands

Python 3.11+; dependencies numpy, scipy, numba, pandas, mpmath, matplotlib.

```
python test_stage_Q.py
python run_stage_Q.py                 # ~20–30 s, recomputes local interval matrices and angular scan
python verify_expansive_witness.py    # interval expansion lower bound
python run_cocycle_fast_Q.py         # 912 starts, compiled tangent transport
python make_figures.py
```

The `srcP` directory is the complete frozen Stage P source and coefficients, including prior model sources. It is copied for exact reproduction, not a replacement model.

## Interval scopes and exclusions

- mpmath.iv uses 48 decimal digits for interval operations in the newly reused local inverses. Each stored binary64 input is promoted using its exact decimal expansion (i.e., interpreted as an exact dyadic rational).
- The local theta=0 matrices and a single expansion witness are interval verified at the explicitly frozen candidate.
- Angular-grid and 912-step cocycle results are ordinary float64 numerical diagnostics.
- An analytic tail bound from Stage P applies to the frozen invariance residual beyond Fourier order 128; it **does not** prove invertibility of the complete operator or a negative radii polynomial.

## Key generated files

- `Q_all57_interval_local_inverses.csv`
- `Q_interval_expansion_witness.json`
- `Q_angle_sampling.csv`
- `Q_multireturn_normal_sample.csv`
- `Q_multireturn_summary.csv`
- `Q_summary.json`
- Three original figures.

## Next logically required work

A rigorous interval cover for all angles/57 components of the normal cocycle through 912 iterates (possibly with QR/cone-adapted wrapping control), then an explicitly validated full Fourier-gauge inverse and interval nonlinear derivative estimates sufficient to produce a genuinely negative radii polynomial at a specified radius. This is separate from experimental fracture validation.
