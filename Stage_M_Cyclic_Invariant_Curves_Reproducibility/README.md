# Stage M — Numerical geometry and cyclic invariance of 57 closed-curve candidates

**Research manuscript:** *Delayed Dissipative Dynamics and Branching Instabilities in Fracture Systems: A Nonlinear Dynamical Framework*, section 7.13 / supplement Appendix Q.

## Provenance

This archive reuses the unchanged 36-dimensional delayed map from Stages J–L (source copied under `base/stage_K/src/`). The primary experiments use `mu0=3.86`, delays `(1,3,5)`, anisotropic coupling and `stage_J.parms(rIII,sIII=0.987)`. All values are dimensionless theoretical model parameters and **have not been calibrated against independent synchronized PMMA measurements**. No experiments on actual specimens were performed during Stage M.

The directory tree reproduces the source paths required by the new Python scripts. Prior Stage L also reported a 57-component kNN graph and an unstable period-57 orbit from Stage K; Stage M tests approximating invariant curves rather than treating the kNN result as a proof.

## Main new findings (strictly numerical)

- With 75,000 burn-in steps and 57,000 recorded iterations, locked histories have 57 kNN components with pure indices modulo 57, while the drifting control at `rIII=0.72375`, seed 451 has one connected graph.
- Component-wise PCA-angle parametrizations with 16 Fourier harmonics reduce median held-out reconstruction error to about `3e-6` of the full attractor RMS size.
- For each of 57 components, applying the exact map to 80 **off-trajectory curve points** yields median normalized one-step-to-next-curve RMS error near `2e-6`; 57-step self-curve error is about `2.67e-6`.
- All 57 approximated circle maps have mesh degree +1, strictly increasing observed projected angle and positive observed derivative norm. This is not a continuum-certified topological embedding.
- For 57 components × 2 sampled points and each of two parameter sets, the maximum projected normal singular gain exceeds one after a single 57-step return (`3.120` / `3.083`). After 16 returns, the maximum of the **sampled** gains is `0.865` / `0.805` (contraction in these finite samples).

**Not established:** a formal proof of smooth 57 invariant circles; validated sup-norm invariance defects; a continuous invariant normal bundle or uniform normal hyperbolicity; complete topology and disjointness; exact basin boundaries; a proved torus breakdown scenario; experimental quantitative fracture validation. Direct orbit recurrence `F^57(X_n)=X_{n+57}` does **not** count as an invariant-set certificate.

## Requirements

Python 3.11+; NumPy, SciPy, Numba, Pandas, Matplotlib, scikit-learn. For manuscript regeneration: python-docx and Pandoc. For image conversion to PDF pages: optional LibreOffice. This archive contains no fonts.

## Execution order

```
python test_M.py
python experiment_M.py
python fourier_M.py
python verify_M.py
python certify_numeric_M.py
python normal_uniform_screen_M.py
```

`experiment_M.py` produces component separation, PCA and local-tangent diagnostics; `fourier_M.py` yields cross-validated fits; `verify_M.py` screens topology and long-horizon projected normal amplification; `certify_numeric_M.py` is named historically but performs **numerical, not rigorous, certification** of the 57 curve candidates; `normal_uniform_screen_M.py` tests a finite grid of tangent-space normals. `build_docs_M.py` needs the Stage L manuscript filenames in `/mnt/data`, and is supplied as an editing record rather than a standalone document builder.

## Key data files

- `phase_structure.csv`: 57-component kNN graph and drifting negative control.
- `component_PCA.csv`, `embedding_topology.csv`: local/global dimensionality and winding of interpolated curves.
- `fourier_heldout.csv`: external-to-fit held-out error, order 2–16.
- `all_57_F57_invariance.csv`: one-step and 57-step invariance defects on *off-trajectory* Fourier points.
- `F_one_step_cycle_defects.csv`, `F57_invariance_defects.csv`, `F57_invariance_order_scan.csv`: checks across orders and representative components.
- `tangent_transport.csv`, `normal_singular_values.csv`, `normal_multireturn.csv`, `all_57_normal_screen.csv`: finite-sample tangent/normal diagnostics.
- `figure_M*.png`: illustrations for the manuscript and supplement.

The checked Word documents are delivered separately. All new displayed equations in those documents are native editable Office Math objects (OMML).
