ONLINE RESOURCE 2 — DELAYED ENERGY-PARTITIONED MAP: COMPUTATIONAL ARCHIVE
Author: Lucas Máximo Alves | For review with Nonlinear Dynamics, 20 November 2026.

This archive is a curated set of SOURCE-DERIVED scripts, CSVs and figures.
The original source model stage_G.py is the canonical definition of the map.
The stage_I.py imports source_H.source_G.stage_G; when running it outside the
full original source tree, replace its import with `from stage_G import Model`
(or use the complete original Stage S reproducibility archive).

Numerical reports are NOT certification theorems. See main manuscript and
Online Resource 1 for the distinction. CSV are unmodified copies of the
previous computational workflow. Figures are freshly constructed from these CSVs.

Python software: numpy, scipy, pandas, numba, matplotlib; selected normal-form
scripts from the original workflow also use JAX. Code has not been verified
in a fully pinned clean-environment rebuild of all original experiments.

Current editorial and integrity blockers: human verification of funding, conflicts,
references, model novelty and code release; no public repository DOI currently exists.

For full originals and advanced interval/affine scripts retain the separate
Stage_S_Lohner_Affine_QR_Reproducibility.zip archive from prior work.

Complete original scientific source, including nested stage_G/stage_I/stage_J
and advanced interval scripts, is included under full_source_archive/.
The curated scripts/ alone are not a complete executable reconstruction.
