# Stage G — independent modal delays and anisotropic normal forms

**Manuscript:** Delayed Dissipative Dynamics and Branching Instabilities in Fracture Systems: A Nonlinear Dynamical Framework (Sect. 7.7; Supplement Appendix K).

## Scientific provenance and scope

The code extends the bounded, softmax energy-partition constitutive bridge of Stage F from common delay m to independent sampling lags `delays=(mI,mII,mIII)`. All gains, weights and lags are dimensionless. `a_i` denotes a phenomenological mode-associated internal activity, **not** the measured Cartesian crack-tip velocity or a measured fracture-mode intensity; `p_i` denotes an allocated secondary dissipative power fraction with residual share `p0=1-sum(p)`.

The complete state has `6*(max(delays)+1)` dimensions. For unequal componentwise lags the nonlinear delayed inputs are assembled componentwise before the mixed-mode map is evaluated. No unreported PMMA experimental time series are introduced. The code simulates and analyzes a specific phenomenological closure; it does not prove a universal route to chaos or calibrated mixed-mode crack branching.

## Environment and reproduction

Install requirements, preferably in an isolated Python environment:

```
python -m pip install -r requirements.txt
```

Run in this order:

```
python stage_G.py
python double_NS.py
python verify_G.py
python plot_G.py
python test_G.py
```

For reproducible single-thread BLAS performance, use `OPENBLAS_NUM_THREADS=1`; enabling `jax_enable_x64` is built into the code. The baseline `stage_G.py` main function prints local crossing estimates. `double_NS.py` evaluates the **full** 36-dimensional 2nd/3rd derivative tensors by JAX automatic differentiation. `verify_G.py` runs four 42,000-iterate trajectories, discarding the first 30,000 and estimating two finite-time Lyapunov exponents (not the complete 36-dimensional spectrum). Fixed random seeds in the code are used only for initial states.

## Outputs and reproducibility targets

- Controlled Stage-F equal-delay m=(1,1,1) critical baseline gain: `3.6325548337` and original full-12D l1 approximately `-1.5952430`.
- Delay (1,2,3): first spectral crossing via lambda=-1 at `mu_c≈3.217659`.
- Delay (1,3,5): first crossing via a complex pair at `mu_c≈3.315169`, with l1 approximately `-0.753264`.
- Double Neimark–Sacker spectral intersection for (1,3,5): global gain `mu_c≈3.3445412551`, mode-III gain `sIII≈0.9858235224`; four critical multipliers and max noncritical modulus `0.9436880`.
- Two-parameter transverse unfolding determinant: `0.13773590`.
- Full-state radial cubic coefficient matrix approximately `[[-0.97154348,-0.01947180],[-0.00954882,-0.75328808]]`; determinant `0.73166618`.
- The two-mode nonlinear simulation has projected average radii ≈0.04472, 0.05130 and leading **finite-time** Lyapunov estimates ≈−0.000097, −0.000218. The frequency ratio is near rational 11/12, so persistence of an irrational torus is **not** established.

## Files

- `stage_G.py`: exact model, stationary branch, analytic Jacobian, full-spectrum root searches, full state update.
- `double_NS.py`: unit-pair intersection, 2D unfolding rank, complex cubic homological coefficients.
- `verify_G.py`: nonlinear single/both-mode trajectories and two leading FTLE estimates.
- `plot_G.py`: figure production.
- `test_G.py`: deterministic checks on the saved results and invariance.
- `first_instability_scan.csv`: six configuration scan.
- `double_NS_cubic.csv` and `double_NS_unfolding.csv`: two-pair cubic and transversality data.
- `nonlinear_unfolding_validation.csv`, `trajectory_*.csv`: nonlinear regimes, centered projections and conserved energy shares.
- `figure_G*.png`: figure graphics for manuscript and supplement.

## Limits

This is an analytical/computational investigation in a discrete-time constitutive *surrogate*. Time-lag parity is not a physical property of fracture times without an independently justified discretization. A generic double-Neimark–Sacker point can be close to high-order phase locking; claims of a physical torus, RTN chaos, PM-I scaling and real fracture branching require separate investigations. The present code does not provide experiment-level model identification.
