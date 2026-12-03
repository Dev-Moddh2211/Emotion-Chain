# EmotionChain: presentation notes

## Project

EmotionChain evaluates speech emotion recognition on RAVDESS using leave-one-actor-out (LOAO) cross-validation. Each test fold contains one actor not used for training.

## Main results

- Full 425-feature SVM: 61.8% ± 8.1% in the ablation CSV; the model-comparison CSV reports 58.45% ± 9.27%. Weighted F1 0.606 appears in the ablation CSV.
- Enhanced BiLSTM: 64.9% ± 11.5%; weighted F1 0.633.
- Transformer: 68.0% ± 9.4%; weighted F1 0.665.
- Soft-voting ensemble: 68.1% ± 9.4%; weighted F1 0.668.

The SVM is the appropriate non-sequence comparator, but its reported accuracy must be reconciled before selecting a headline score. Sequence models use six-utterance windows, and their higher scores may reflect the dataset's file ordering.

## Important limitation

RAVDESS files are grouped by emotion within actor/session groups. In the supplied order, the next label matches the current label with probability 0.875. This gives sequence windows label information from the corpus layout. The current results do not show how much of the sequence-model gain this explains. The per-class metrics table also covers 2,308 examples, while the feature set contains 2,452; the difference is undocumented.

The earlier chi-square analysis treated overlapping adjacent label pairs as independent. Its p-value is not reliable under that assumption, and the result should not be used to claim that natural emotional transitions are non-random. The transition matrix is descriptive only.

## Follow-up

Construct windows so that their positions do not reveal target labels, rerun the actor-held-out evaluation, and report fold-level comparisons against the acoustic SVM. Any transition analysis should account for dependence between adjacent pairs and the corpus ordering.

## Reproducibility note

This folder contains outputs and selected model artifacts, but not the feature-extraction code, training/evaluation scripts, raw audio, or an environment specification. It is not sufficient to reproduce the reported metrics from scratch.
