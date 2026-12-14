# Stage R — Interval contraction attempt for 57 cyclic Fourier charts

## Scientific decision

**NOT CERTIFIED:** no rigorously uniform upper bound below one was obtained for the projected normal cocycle of 912 steps on all 57 components and all circle angles. This bundle does not prove invariant-curve existence, nonexistence, or normal hyperbolicity. It supplies reproducible positive finite tests and a rigorously enclosing interval-box failure diagnosis.

## Exact source and parameters

Model and degree-64 curves imported from the original Stage Q package, bundled here in `source_Q/srcP/`. The input source includes the Stage G–P map implementation and the candidate `P_candidate_q64.npz` (57 Fourier coefficient arrays, 36-dimensional states). Gain mu0 = 3.86, rIII = 0.725 and modal integer delays (1,3,5). All outputs concern a dimensionless phenomenological model; no new experimental data are fitted.

## Numerical and interval diagnostics

- `R_adaptive_912_gain_samples.csv`: adaptive **numerical** 912-step projected normal gains, 1,046 samples across all 57 components. Highest observed = 0.8810781031176139.
- `R_tangent_normal_frame_samples.csv`: **numerical** tangent covariance and phase derivative errors at 912 component/phase nodes. Maximum relative tangent defect = 3.193e-11.
- `endpoint_vs_quotient.csv`: **numerical** direct endpoint versus repeated orthogonal projection comparison for eight trajectories.
- `R_interval_local_normal.csv`: **interval-enclosed local** 36×36 one-step normal matrix entries on eight small angular boxes, using `mpmath.iv` at 42 decimal digits. The conservative norm estimate is not the 912-step product.
- `R_interval_wrap_multicomponent.csv`, `R_interval_wrapping.csv`: **outward interval state inclusions** from natural and centered mean-value forms, showing loss of useful coordinate widths by 45–120 steps in the tested boxes.
- `Figure_R*.png`: figures for the article and report.

## Environment and reproduction

Python 3.11 or later, numpy, scipy, pandas, matplotlib, numba, mpmath, python-docx (only for preparing the Word files). No network access or external dataset is required.

From this folder:

```bash
python test_stage_R.py
python stage_R_tangent_frame.py
python stage_R_interval_normal.py
python stage_R_interval_wrapping.py
python R_extra_wrap.py
python test_compare.py
python stage_R_adaptive.py
python stage_R_figures.py
```

`stage_R_adaptive.py` performs costly 912-step products and may take longer than the short tests. For interval arithmetic, conversion of binary64 model coefficients to exact decimals is explicit in the source. `mpmath.iv` encloses the elementary interval operations; the resulting interval state boxes remain conservative but become uninformative due to wrapping. All filenames with “interval” have scope limitations documented in the CSV columns and manuscript. Nothing herein establishes a continuum all-angle contraction inequality.

## What is needed for a proof

Implement actual moving-frame Taylor-model or affine-arithmetic enclosures with interval QR/Lohner reconditioning, validate 57 chart transitions, rigorously bound the error of the approximate invariant curves and the normal-bundle splitting, and produce interval upper bounds for the 912-step product on an adaptive angular cover. Only after that could a verified inverse and radii-polynomial proof be attempted.
