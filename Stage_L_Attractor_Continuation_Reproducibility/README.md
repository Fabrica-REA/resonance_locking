# Stage L — Attracting-set continuation, transverse stability and hysteresis

**Source model:** unchanged Stage-J/Stage-K 36-dimensional discrete map, including delays `(1,3,5)`, anisotropic couplings, softmax dissipation and exact analytic Jacobian. Main control: `mu0 = 3.86`, `rIII`; the remaining parameters come from `stage_K/src/stage_J.py` and `stage_K/src/stage_I.py`. These quantities are dimensionless and **not** fitted to original PMMA time series.

## Status of claims

Numerically supported:
- A synchronised branch exhibits one near-zero Lyapunov exponent and a negative second exponent (e.g. `lambda2 ≈ −0.001566` at `rIII=0.726`), giving an approximate 57-iterate normal contraction factor `exp(57*lambda2) ≈ 0.915` **conditional on a one-dimensional tangent bundle**.
- Its finite-sample 10-neighbour graph has **57 components** cyclically permuted in a 17,000-point consecutive time series. The 57-count persists for finite subsamples covering 240,000 steps at `k=5,10,15`. This does **not** certify 57 smooth circles.
- Different initial histories exhibit long-lived phase-drifting and 11:12-locked responses near `rIII=0.72375`; direct warm-started parameter continuation exhibits history dependence (finite-iteration hysteresis).
- The distinct unstable 57-cycle from Stage K has `max |Floquet| ≈ 9.747`, compared with an inferred attracting-set normal factor about 0.915. Its sampled nearest distance to the attractor cloud is about 0.267 of the attractor RMS state-space radius.

**NOT established:** rigorous normal hyperbolicity, a smooth invariant-circle embedding, a certified multi-component topology, the exact basin boundary, identification of the Stage-K folds as the Arnold-tongue boundaries, a proved torus-to-chaos route, or experimental validation in fracture mechanics.

## Important source interpretation

The nearest-neighbour connected-component count is a graph property depending on sampling and neighbour number. The Jacobian QR spectra are finite-time numerical estimates. The term “normal exponent” requires independent verification that the unique neutral Lyapunov direction is the tangent to the attracting invariant set. Fourier parameterizations tried with simple modal phases have poor out-of-sample error and do not solve the invariance equation with certified bounds.

## Quick start

Install Python 3.11+ with `numpy`, `scipy`, `numba`, `pandas`, `matplotlib`, `python-docx` (the latter only for regenerating documents). `pandoc` is needed only to regenerate native Word equations.

From this folder:

```
python test_L.py
python spectral_continuation_L.py
python refined_L.py
python long_coexistence_L.py
python local_geometry_L.py
python graph_permutation_L.py
python components_L.py
python attractor_continuation_L.py
python boundary_continuation_L.py
python compare_KL.py
python plot_L.py
```

Some long runs use hundreds of thousands of discrete iterations and will take longer than the smoke test. Each script has exact fixed initialization seeds and generates CSV output and/or figures in the same directory. The Stage K source tree is bundled locally under `stage_K/` so the Stage L scripts work after extraction into a new directory; do not rename that subdirectory. To regenerate Word documents, `build_stage_L_docs.py` requires changing its absolute input manuscript paths to local filenames.

## Data files

- `continuation_LE.csv` — coarse QR spectrum, physical-domain checks, phase coherence and 57-step factor (two initial histories).
- `refined_boundaries.csv` — longer QR scans near resonance edges.
- `long_multistability.csv` — independent histories, long-run exponents and phase drift segments.
- `local_geometry.csv` — full-space k-NN local PCA.
- `connectivity_sensitivity.csv` — k-NN component robustness over longer histories.
- `component_permutation.csv` — full-space component successor permutation from subsampled maps; the 17,000-step single-step check is described in the manuscript.
- `hysteresis_continuation.csv`, `extended_hysteresis.csv` — direction-dependent parameter continuation.
- `figure_L*.png` — numerical figures in the article and supplement.

## Reproducibility caveats

Two workflows were also used as negative controls: `fit_L.py` / `fit_L_half.py` (single modal phase Fourier fitting) and `spectral_embedding_L.py` (graph Laplacian phase). Neither gives a rigorous smooth-circle certificate. The original Stage-K source package is preserved for independent verification of shooting and Floquet comparisons. No physical rupture experiments were performed in this study.
