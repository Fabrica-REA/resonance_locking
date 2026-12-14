# Stage F — Center-manifold and Neimark–Sacker normal form

**Model**: exact permutation-symmetric reduction of the 12-state, m=1 bounded 3-activity/3-secondary-share allocation map from Section 7.5 of the accompanying manuscript.

## Reproduction (offline)

Python 3.10+; dependencies: `numpy scipy pandas matplotlib jax jaxlib` (JAX only needed for `validate_F.py`).

Run from this folder:

```shell
python stage_F.py
python validate_F.py
python plot_F.py
```

`bridge_experiment.py` is provided verbatim from the preceding Stage E for the full 12-dimensional Jacobian and full-system map. No experimental data are loaded or needed.

## Central facts

- At m=1, r=0.7, alpha=0.28, epsilon=0.06, kappa=3.5, u0=2, T=1, the first complex pair becomes critical as mu0 increases for gamma=0, 0.2 and 0.5.
- Nonresonance through order four, strictly stable noncritical multipliers, positive radial crossing speed and negative first Lyapunov coefficient are checked and recorded in `normal_form_coefficients.csv`.
- Right eigenvector q has Euclidean norm one and first component real-positive; left adjoint eigenvector p is normalized using the Hermitian product p^H q = 1. Thus l1's numerical magnitude is convention-dependent while its sign is invariant.
- Quadratic tensor B and cubic tensor C are computed analytically and verified against 64-bit JAX automatic differentiation.
- The normal-form amplitude prediction is compared against nonlinear direct iteration at offsets on both sides of onset.
- Unequal initial modal histories are integrated in the full 12-state map and converge to the invariant synchrony slice (tested parameter cases only).

## Outputs

- `normal_form_coefficients.csv`: critical eigenpairs, l1 and transversality
- `autodiff_tensor_check.csv`: independent AD comparison of 1st/2nd/3rd derivatives
- `full_system_verification.csv`: rotation estimate, synchronization, nonnegative energy shares
- `orbit_amplitudes.csv`, `amplitude_prediction_comparison.csv`: pre- and post-onset nonlinear amplitudes
- `figure_normal_form_and_amplitude.png`, `figure_F_normal_form_validation.png`: manuscript figures

## Limitations

This is a *local bifurcation theorem* for a specified, smooth, dimensionless, symmetric energy-partition realization. It does not fit PMMA data, identify real fracture power-transfer coefficients, prove microbranching or reproduce all three global routes to chaos. It also does not establish that the computed rotation number is irrational; possible locking at finite parameter offsets has not been excluded. The case gamma=0.5 has mu_c close to 4, so the physical gain bound leaves a narrow supercritical interval.

The reported scalar center dynamics are an *exact invariant reduction* of the full 12-state model, not a claim that the original 12-state model is globally four-dimensional. The two-dimensional local center manifold is inside the invariant synchronous 4-space because all remaining multipliers are strictly contracting at the onset. Different modal delays and broken symmetries are not covered.

OpenAI ChatGPT assisted mathematical analysis, drafting and code generation; results require independent scientific review before submission.

## Full-state symmetry-breaking test (additional Stage F verification)

Run `python asymmetric_F.py` for an independent computation directly in the full 12-variable phase space. This test perturbs W, the three gains, gamma_i and kappa_i away from exact permutation symmetry, solves the nonuniform equilibrium, and computes A/B/C in full dimensions using 64-bit JAX differentiation. The calculated first Lyapunov coefficient is negative (`asymmetric_full12_normal_form.csv`), and the code produces `figure_F_asymmetric_modes.png` from asymmetric initial histories. The full-state l1 magnitude depends on normalization and must not be directly compared with the four-dimensional l1 magnitude; only the sign and proper normalization are invariant conclusions.
