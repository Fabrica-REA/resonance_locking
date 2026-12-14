EXPERIMENT A — independent spectral checks for the delayed convex memory map
Run: python experiment_A.py
Requires Python 3.10+, numpy, matplotlib (standard library csv/pathlib).
Outputs: spectral_table.csv, first_crossings.csv, lyapunov_spotchecks.csv, figure_A_stability.png.
The scan is a model-level diagnostic, not a measurement or PMMA calibration.
The script regenerates the outputs and prints numerical summary diagnostics.
Numerical root splitting of exact double roots at ~1e-8 is expected in double precision.
The condition mu<=4 is specific to logistic invariance on [0,1].
