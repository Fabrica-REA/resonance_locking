# Stage K — Resonant period-57 orbits, Floquet multipliers and saddle-node folds

## Reproducible model

Exactly the dimensionless 36-state delayed dissipative map from Stage G–J (Stage-J originals under `src/`), with modal delays `(1,3,5)`, global gain `mu=3.86`, mode-III memory weight `rIII` (other weights `0.7`) and mode-III scale `0.987`. These are **not** experimentally calibrated PMMA parameters.

## Verified numerical findings

- Newton shooting of `F^57(X) - X = 0` from two independently chosen phases converged with residuals ~1e-12, and with 14 starting phases to one orbit modulo cyclic shifts. A direct attractor trajectory does **not** close after 57 steps (normalized mean return ~0.614).
- The exact orbit is a 57-cycle with winding numbers **(-22,-24)** in the two projected Stage-J complex-mode angles: 11:12. Both complex projections stay bounded away from zero on the orbit.
- At `mu=3.86, rIII=0.726`, two Floquet multipliers equal approximately **-5.47021460 ± 8.06733540 i**, modulus **9.74705844**. The cycle is unstable, **not** the observed phase-locked attractor.
- Full monodromy tangent matrix checked independently against directional centered differences: relative error ~1.85e-8.
- Pseudo-arclength continuation locates two **local period-57 fold** states where a real Floquet multiplier is +1:
  - `rIII = 0.7211766401279531`: parameter coefficient `beta ≈ -4.113315`, quadratic coefficient `a ≈ +1.903016`.
  - `rIII = 0.7265834501584464`: `beta ≈ +1.124786`, `a ≈ -0.998638`.
  These coefficients were checked at three finite-difference step sizes; signs depend on eigenvector orientation but their nonzero magnitude is the nondegeneracy criterion. At both fold points, the 57-step return residual is smaller than 2e-14.
- All samples of the exact cycle and continued branches stayed in `0≤activity≤1`, `p_i≥0`, and `sum p_i≤1`.

## Crucial limitations

1. The attracting phase-locked set identified in Stage J is not thereby identified with the **unstable** period-57 orbit. Two detected folds may be on different branches and cannot be assumed to be the Arnold-tongue boundaries.
2. No invariant-circle or torus equation was rigorously solved; no interval-arithmetic proof of the bifurcation boundaries is given.
3. No PMMA experimental time series was fitted. These are dimensionless surrogate-model results, not experimentally established crack-branching thresholds.

## How to execute

Install Python 3.11+ with `numpy`, `scipy`, `pandas`, `numba`, `matplotlib`, `python-docx`; `pandoc` is also required only for regenerating Word documents. From this folder:

```bash
python test_K.py                # short independent smoke test
python experiment_K.py          # return scan and Newton shooting
python continue_K.py            # Floquet spectrum, numerical Jacobian, branch stepping and multistart
python refine_fold_K.py         # fine parameter continuation
python pseudo_arclength_K.py    # 37-dimensional pseudo-arclength continuation
python certify_fold_K.py       # two +1 unit-multiplier folds and nondegeneracy
python winding_K.py            # verify (-22,-24) phase windings
python plot_K.py               # regenerate figures
```

`experiment_K.py` is run automatically first if wanting to regenerate all data files. Some scripts read the CSVs written by predecessors. `build_stage_K_docs.py` uses the original Stage-J Word files and paths under `/mnt/data`; adapt the paths if running elsewhere.

## Contents

- Four journal-ready diagnostic figures and CSV tables.
- Source code and original Stage-J model code in `src/`.
- Main paper and mathematical supplement delivered separately as DOCX files, with new native OMML editable equations.
