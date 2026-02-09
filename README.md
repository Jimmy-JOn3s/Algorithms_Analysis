# Interval Scheduling Assignment

## Quick Start
- Open `assignment1.ipynb` in Jupyter/VS Code; all cells already executed with inline plots.
- Plots also saved under `plots/` as PNGs for quick viewing or report export.

## Notebook Guide
- **Imports & Config**: first code cells set matplotlib backend, styles, and experiment settings.
- **Dataset Generation**: Step 1 markdown + generator function `generate_intervals`.
- **Greedy Algorithms**: EFT/EST/SD implementations and feasibility check.
- **Exhaustive OPT**: brute-force solver for small `n`.
- **Quality Experiment**: runs trials vs. OPT; plots saved/displayed.
- **Runtime Experiments**: greedy (log–log + normalized) and exhaustive runtime with saved plots.
- **Findings & Report Summary**: final markdown sections summarizing results and artifacts.

## Artifacts
- `plots/intervals_alpha*.png` – overlap visualization across α.
- `plots/quality_alpha*.png` – greedy quality vs OPT.
- `plots/greedy_runtime_alpha*.png` & `plots/greedy_normalized_alpha*.png` – empirical complexity.
- `plots/exhaustive_runtime.png` & `plots/exhaustive_normalized.png` – exponential growth check.

## How to Re-run
1) `SHOW_PLOTS` flag in config cell controls inline display; leave `True` to see plots in the notebook.
2) Run all cells top-to-bottom; runtime is short (greedy up to 2^15, exhaustive up to n=15).
3) Plots overwrite in `plots/` each run.

## Notes
- Matplotlib may warn about cache directory; set `MPLCONFIGDIR` to a writable path to silence.
- Dataset generation time is excluded from runtime measurements by design.
