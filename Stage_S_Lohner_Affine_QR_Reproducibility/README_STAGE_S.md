# Stage S — Affine Lohner / moving QR audit for the delayed dissipative map

## Scientific decision

**Partial implementation success; no full global certification.** The state-set generator representation carries selected angular cells through 912 discrete steps and selected interval QR factor checks pass. This is NOT a proof of normal contraction over all 57 invariant curves, nor a proof of the existence of the curves. The code models a phenomenological dimensionless system, without independent experimental validation.

### Exact source

The model is the original 36-state map under `../stage_R/source_Q/srcP/base/stage_K/src/stage_I.py`, with non-linear delayed updates, analytic tangent Jacobian, gain 3.86, mode-III memory `rIII=0.725`, modal delays `(1,3,5)`, and scale vector `(1,1.005,0.987)`. The fixed 57-component Fourier candidate is `../stage_R/source_Q/srcP/P_candidate_q64.npz`. The bundle is self-contained after extraction; do not modify the data when reproducing the reported figures.

### Main codes and output files

- `stage_S_affine.py` — Lohner-type independent affine-generator propagation, nonlinear interval Jacobian remainder, and QR reconditioning every `p` steps; floating-roundoff reserves are conservative but NOT end-to-end certified.
- `stage_S_lohner.py` — negative control: state error is converted to boxes each step, causing severe wrapping.
- `stage_S_scan.py` — numeric coverage of one angular cell per component and CSV outputs.
- `stage_S_interval_qr.py` — outward interval audits of selected frozen-point and angular-tube QR factors of the tangent Jacobian.
- `stage_S_compression_qr_check.py` — outward interval verification of 9 actual compression matrices, including invertibility of binary64 `Q` matrices.
- `stage_S_initial_interval.py` — rigorous interval evaluation of the 57 initial Fourier centers and derivative values, with binary64 coefficients treated as exact inputs.
- `stage_S_sample_validation.py` — 11-point nonlinear sample check at checkpoints for three components; NOT a proof.
- `stage_S_figures.py` — generates four figures and the comparison CSVs.
- `test_stage_S.py` — fast smoke test.
- `S_all57_affine_912.csv` — 57 component-specific 912-step state-tube summaries. Each component has **one** selected angular cell; this is *not* a full circle cover.
- `S_interval_QR_point_audits.csv`, `S_interval_QR_tube_audits.csv`, `S_actual_compression_QR_interval.csv` — selected mathematical QR checks.
- `Stage_S_Main_Section.md`, `Stage_S_Technical_Appendix.md` — article and supplement source with clear distinctions between certified local QR facts and globally unproven statements.

### Reproduction

Python 3.11+, `numpy`, `pandas`, `scipy`, `numba`, `mpmath`, `matplotlib` and `python-docx` are recommended. From `stage_S_repro/stage_S`:

```bash
python test_stage_S.py
python stage_S_affine.py --depth 12 --steps 912 --compress 0 16 57 --components 20
python stage_S_scan.py --first 0 --last 8 --depth 12
python stage_S_interval_qr.py
python stage_S_compression_qr_check.py
python stage_S_initial_interval.py
python stage_S_sample_validation.py
python stage_S_figures.py
```

To repeat all 57 cells, use `stage_S_scan.py --first a --last b` for contiguous partitions covering `[0,57)`. QR-point checks and all measurements remain finite unless all output angles and all 912-iteration variational matrices are rigorously covered. Numbers in `S_all57_affine_912.csv` are conditional on the documented floating-point roundoff reserve; the only strictly interval-verified assertions are scoped in the QR audit files and Fourier-center checks.

### Requirements for the next mathematical proof

1. Prove directed rounding for **every** matrix-generator multiplication and QR recompression (or compute them with interval matrix products instead of conditional IEEE budgets).
2. Cover all 57 *entire* angular circles adaptively, not just one cell per component.
3. Extend affine/QR enclosures to the complete 36×36 variational cocycle and exact normal bundle and establish a uniform spectral gain upper bound below 1 at 912 steps.
4. Establish existence of nearby exact invariant circles and then revisit inverse bounds / radii-polynomial criteria.

The Lohner paradigm and the distinction between enclosure of a reachable state set and rigorous $C^1$ variational enclosures follow the mathematical literature by Zgliczyński and, for multiple-delay systems, Szczelina and Zgliczyński. Those authors' published theorems are not reproduced here.
