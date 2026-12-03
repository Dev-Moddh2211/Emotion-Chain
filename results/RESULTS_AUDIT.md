# Results audit

The repository contains output from several runs and model configurations. This note maps each reported score to its available artifact and records the limits of the saved evidence.

## Historical baseline

The original 411-feature notebook output records a BiLSTM with window=5 at 62.37% mean LOAO accuracy (SD 10.35%) and mean fold weighted F1 0.6082 (SD 11.96%). These are saved notebook summaries; the repository does not contain the underlying 24 fold values as a separate file.

## Acoustic SVMs

- `ablation_results.csv` reports 61.7975% ± 8.1117% accuracy and 0.6061 weighted F1 for the full 425-feature set. The enhanced notebook's ablation function uses an RBF SVC with C=10 and `gamma="scale"`.
- `table3_model_comparison.csv` reports 58.45% ± 9.27% for an RBF SVM with C=10 and gamma=0.005. The notebook's comparison baseline also uses balanced class weights.
- These are different model configurations. The two values should not be described as conflicting measurements of one identical SVM. The comparison CSV omits weighted F1 and fold-level values.

## Sequence models

- `table3_model_comparison.csv` records 64.9% ± 11.5% for the enhanced BiLSTM, but it contains only the mean and standard deviation, not the 24 actor-level scores. The report gives weighted F1=0.633; the pooled per-class table gives weighted F1=0.649 over all 2,308 window targets. These likely use different aggregation methods, but the source output needed to confirm that is not saved.
- `ensemble_loao_results.csv` contains 24 actor rows. Recalculated from that file, mean accuracy is 68.1028% with population standard deviation 9.4000%; mean weighted F1 is 0.66765. These reproduce the rounded 68.1% ± 9.4% and 0.668 in the project summary.
- The older report lists a Transformer result of 68.0% ± 9.4%. The saved notebook output from another run reports 65.28% ± 10.81%. No fold-level Transformer result file is included, so the 68.0% result cannot be traced to a complete saved fold table.

## Comparison limits

Sequence windows predict the label at position `i + 6` from the six items before it. This leaves 2,308 targets across 24 actors. The flat SVM ablation evaluates utterances without this window restriction, so its accuracy does not use the same test rows. The ensemble uses the windowed target rows when combining model probabilities, but a matched standalone SVM result for those same targets is not saved.

Sorted by actor and filename, the metadata has 2,122 equal-label adjacent pairs among 2,428 pairs (0.874). The earlier chi-square p-value treated pairs as independent even though pairs overlap and the file order groups labels. The p-value is not reliable and is not used as evidence of natural emotional transitions.

## What is reproducible from this repository

The two notebooks now contain the baseline and enhanced experiment code, use `RAVDESS_ROOT` instead of the original machine-specific path, save generated outputs into the project folders, and clear old notebook outputs. The supplied precomputed feature matrix and metadata can be inspected directly. Raw audio and the original package lockfile are not included. Re-running training may produce different values because the execution environment and all historical random states were not preserved; fixed seeds have been added for future runs.
