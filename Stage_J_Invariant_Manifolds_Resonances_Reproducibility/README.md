# Stage J — Invariant-surface reconstruction and resonance screening

## Scope

Research package for a **dimensionless 36-state delayed dissipative surrogate** used in Stages G–I. Modal memory delays `(1,3,5)` are held fixed, and the mode-III *memory weight* `rIII` (not its delay) varies jointly with global gain `mu`. This is **not an experimentally fitted fracture mechanics model**.

## Main findings

1. Two-angle empirical Fourier reconstructions converge rapidly for gain 3.40–3.70, but lose predictive accuracy near gain 3.86 and above. The reconstructions use *observed* projected phases. **No Newton-Fourier invariant-torus equation or a posteriori KAM bounds were solved**.
2. Zero 11:12 detuning at low gain alone does **not** imply a locked orbit: coherence stays near zero and unwrapped relative phase drifts.
3. At gains 3.86–3.94, a finite-parameter-width 11:12 locked phase band is supported by phase confinement and stable coherence in 120,000-step long simulations with two independent seeds, and by a negative second tangent-QR Lyapunov exponent. Its observed width is **numerical and threshold-dependent**, not a mathematically verified Arnold tongue boundary.
4. An attempted single-angle Fourier reconstruction of the locked region did **not** converge to a high-accuracy invariant circle. Thus **existence/smoothness of the circle, exact boundary mechanisms, invariant torus breakup and mathematical irrationality are not proved**.
5. Earlier results of persistent positive Lyapunov exponents at high gain outside the locking band are reproduced. **No real crack-branching signals or independently measured constitutive coefficients were fitted.**

## Run

Python 3.11+ with NumPy, SciPy, pandas, matplotlib, numba. The exact Stage-I and upstream Stage-G/H Python sources are included for provenance.

```bash
python test_J.py              # fast checks (<10 s on many workstations after Numba compilation)
python stage_J.py             # broad parameter screen and Fourier reconstructions
python refine_lock.py         # extensive 455-point screen, independent-history 120k checks; expensive
python locking_embedding.py  # negative-control single-angle test
python plot_J_final.py        # derived figures and threshold-sensitive bands
```

The original `refine_lock.py` contains a long sweep plus QR checks; comprehensive replication may require sustained computation. `test_J.py` is a smoke test, **not** a substitute for the long calculations.

## CSV and figures

- `stage_J_resonance_map.csv`, `stage_J_fine_lock_grid.csv`: 150-point coarse and 455-point fine scans.
- `stage_J_coherence_convergence.csv`, `stage_J_phase_lock_long.csv`: finite-time and 120k–180k phase comparisons.
- `stage_J_lyap_resonance.csv`: four leading Lyapunov exponents with two seeds and 90k measured iterates.
- `stage_J_fourier_convergence.csv`, `stage_J_embedding_cv.csv`, `stage_J_locked_circle_fit.csv`: graph reconstruction and the unsuccessful locked-circle test.
- `stage_J_tongue_screen_boundaries.csv`: *screened* numerical intervals, not exact saddle-node or Arnold-tongue bifurcation curves.
- `figure_J*.png`: figures.

### Scientific boundary

The relative-phase contrast and second Lyapunov exponent support **finite-time mode locking**. Smooth invariant-torus continuation, certified resonance tongue boundaries, and a global route from torus destruction to hyperchaos remain open. Physical PMMA interpretation also remains unvalidated.
