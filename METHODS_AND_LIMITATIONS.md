# Methods and limitations

## Evaluation

The experiments use RAVDESS features and leave-one-actor-out cross-validation. Each fold trains on 23 actors and tests on the remaining actor. The enhanced notebook fits `StandardScaler` on the training actors within each fold and applies it to the held-out actor.

The 425-feature vector adds Tonnetz statistics, harmonic amplitude, and RMS energy to MFCC, delta, spectral, chroma, and mel features. The enhanced BiLSTM uses windows of six utterances and predicts the following utterance's emotion. The saved comparison table also includes an RBF SVM configured with C=10, gamma=0.005, and balanced class weights; the SVM ablation uses RBF C=10 with `gamma="scale"`.

## File-order effect

The code sorts each actor's rows by filename before constructing adjacent transitions and sequence windows. RAVDESS filenames group utterances by emotion. In the supplied metadata, 2,122 of 2,428 adjacent pairs have the same label (0.874, rounded to 0.875).

For a six-item context window, the first six utterances per actor do not become targets. This leaves 2,308 targets, matching the support total in the per-class report. Since the windows preserve emotion-grouped file order, a sequence model can use recording-session structure. The saved scores do not isolate how much of the apparent sequence advantage comes from this structure.

The earlier chi-square analysis treated overlapping adjacent pairs as independent observations. That assumption is not suitable here, and the data order is structured by the corpus. Its p-value is not reliable evidence about natural emotional transitions. The updated notebooks show descriptive transition counts only.

## Result interpretation

The 425-feature SVM ablation result (61.80% ± 8.11%) and the SVM model-comparison result (58.45% ± 9.27%) use different RBF gamma settings; the latter also uses balanced class weights. They are not duplicate runs of the same classifier.

The SVM ablation evaluates flat utterances, while sequence models evaluate the 2,308 available window targets. The ensemble includes an SVM score aligned to those target rows, but the saved artifacts do not include a standalone SVM evaluation on exactly those same rows. The 64.9% BiLSTM summary and 68.1% ensemble result should therefore be considered exploratory, not a clean estimate of benefit from temporal context. The report lists BiLSTM weighted F1 as 0.633, while the pooled per-class table gives 0.649; the saved fold predictions needed to verify the aggregation difference are absent.

The 24-fold ensemble file supports the reported 68.1% ± 9.4% mean accuracy and 0.668 mean weighted F1. The older report's Transformer value (68.0% ± 9.4%) does not match the 65.28% ± 10.81% saved in another notebook run; no fold-level Transformer file is present to settle the difference.

## Scope and reproducibility

The repository now includes the 411-feature baseline notebook and the 425-feature enhanced notebook. It includes extracted features and model/result artifacts, but not RAVDESS raw audio or an exact historical dependency lockfile. The notebooks use `RAVDESS_ROOT` and fixed random seeds for future runs; hardware and package differences can still change the results.

The experiments do not establish generalization beyond RAVDESS or support psychological conclusions about natural emotion transitions. A stronger follow-up would randomize or otherwise redesign the context windows so filename position does not reveal label structure, then compare sequence and flat models on identical held-out target utterances. Report fold-level predictions and use methods that account for dependent transitions if testing transition statistics.
