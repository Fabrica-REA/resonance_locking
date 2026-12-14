# Stage I — Global-gain transition in the 36-state delayed dissipative surrogate

**Research status:** independently executable numerical analysis of the *previously specified phenomenological map*, not an experimental calibration of fracture.

## Model provenance

- `source_H/source_G/stage_G.py` is a copy from `Stage_H_Global_Dynamics_Reproducibility.zip`, whose Stage G source corresponds to the prior Stage-G 36-dimensional anisotropic model.
- `stage_I.py` reimplements the **same update law** and derives the **exact state-dependent tangent action** for QR Lyapunov analysis.
- Delays: `(1,3,5)`; fixed modal gain scales `(1, 1.005, 0.987)`; other parameters remain as instantiated in `stage_G.Model`.
- Control: dimensionless global gain `mu=3.90 ... 4.00`; neither gain nor integer memory steps has been fit to crack-growth measurements.

## Computations and execution

Python 3.11+ with NumPy, SciPy, pandas, matplotlib and Numba. Install using `pip install -r requirements.txt` (the versions listed are those of the calculation environment, not a claim of cross-platform bit-exact reproducibility).

Run in this folder:

```sh
python test_I.py
python stage_I.py
python long_checks.py
python continuation.py
python phase_diagnostics.py
python section_geometry.py
```

`stage_I.py` runs 15 global-gain values with two independent initial histories: 20,000 burn-in and 25,000 measurement iterations for four Lyapunov exponents, with a further 10,000 iterates for trajectory diagnostics. `long_checks.py` uses a 35,000-iteration burn-in and 50,000 and 120,000 measurement steps for two histories at five gains. QR reorthogonalization is every 10 map steps; the tangent action was checked with centered differences (max ~5.3e-10 at 1e-7 steps for five columns).

`continuation.py` runs 41 increasing and 41 decreasing gain values, each with 14,000 settling and 6,000 measured iterates, inheriting the previous delayed state. Maximum forward-reverse mean modal-I discrepancy: ~9.85e-5.

The phase and section scripts are **qualitative diagnostics** that use the earlier double-Neimark–Sacker eigenvector projection; they do **not** certify a smooth invariant torus, its irrational rotation numbers, or the exact torus-breakup parameter.

## Reproducibility and limitations

- Around gain `3.90`, two leading finite-time Lyapunov exponents approach zero; at `3.94`, the largest is persistently positive but the second is near zero; at `3.96` and `4.0`, at least three leading exponents are robustly positive in two independent 120,000-iteration calculations.
- No conclusive invariant-torus continuation or torus-rupture mechanism was demonstrated. Broad return sections are observed even in nearly neutral regimes. Spectral entropy alone is not a reliable bifurcation classification.
- A selected 11:12 locking diagnostic was negative within tested points but does not exclude other rational resonances.
- Forward/reverse agreement rules out only **large hysteresis in the sampled branches**, not multistability in small or unexplored basins.
- All physical implications concerning microbranching remain conditional; these are simulations of normalized modal activities and energy shares, not an observed crack trajectory.

## Files

- `stage_I_refined_spectrum.csv`, `stage_I_long_convergence.csv`: leading four QR Lyapunov exponents.
- `stage_I_forward_reverse.csv`, `stage_I_multistability_screen.csv`: path-dependence diagnostics.
- `stage_I_phase_diagnostics.csv`, `stage_I_section_geometry.csv`: qualified phase/section diagnostics.
- `stage_I_bifurcation_maxima.csv`: local-maxima scan, **not** an invariant torus proof.
- `figure_I*.png`: source figures.

Computational manuscript and Technical Supplement are separate Word files with native editable equation elements.
