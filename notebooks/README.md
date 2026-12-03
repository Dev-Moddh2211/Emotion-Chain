# Experiment notebooks

Run notebooks from the repository root. They use the `RAVDESS_ROOT` environment variable for the unpacked audio directory; if it is unset, they look under `data/raw/`.

- `emotionchain_baseline_411.ipynb` contains the original 411-feature BiLSTM and SVM ablation. Its generated files go under `artifacts/baseline_411/` so it does not overwrite the enhanced outputs.
- `emotionchain_enhanced_425.ipynb` contains feature extraction, leave-one-actor-out training, model comparisons, and the sequence ensemble. It writes into the top-level `data/`, `models/`, `figures/`, and `results/` folders.

The notebooks have no saved cell outputs. This avoids publishing stale runs and machine-specific file paths. The existing result artifacts are in `results/`. Running the enhanced notebook top to bottom regenerates features and experiments; the full LOAO model runs can take a long time, especially on CPU. The source environment was not recorded, so exact numeric reproduction is not guaranteed.

The transition matrix is computed after sorting by actor and filename. It describes RAVDESS recording order, not natural emotional sequences. The original independent-pairs chi-square and Wilcoxon significance tests were omitted because the saved evidence did not support the claims made from them.
