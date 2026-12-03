# Methods and limitations

## Evaluation setup

The project reports leave-one-actor-out (LOAO) evaluation on RAVDESS. Each fold uses one actor as the test set and the other actors for training. This is a speaker-independent split within this corpus: test speakers do not appear in the training fold.

The reported feature matrix has 425 columns per utterance. The sequence experiments group six utterances into a window and predict an emotion label. The saved result tables report accuracy and weighted F1, but do not include fold-level prediction files for every comparison.

## Finding that changes the interpretation

RAVDESS files are grouped by emotion in their file order within actor/session groups. In the supplied ordering, the next utterance has the same emotion label as the current utterance with probability 0.875. A sequence window can therefore expose label structure through its position and neighboring labels.

This means the observed sequence-model advantage cannot be attributed to learned emotional dynamics from these results. The comparison does not establish how much of the gain comes from the recording order. The sequence results are retained in the result tables for transparency. The full-feature SVM is the appropriate non-sequence comparator, but its reported accuracy conflicts across the supplied CSVs and must be reconciled before selecting a headline result.

The transition chi-square statistic in the earlier analysis treated overlapping adjacent pairs as independent observations. That assumption is not appropriate here, and the ordering itself is structured by the corpus design. The reported significance should not be interpreted as reliable evidence about natural emotional transitions. Transition counts can be shown descriptively, with the ordering caveat.

## What the evaluation supports

- The supplied tables report full-feature SVM accuracies of 61.80% and 58.45%; the disagreement remains unresolved.
- The experiment holds out actors, reducing direct speaker leakage between train and test folds.
- Sequence models achieved higher reported scores under the supplied window construction, but those scores are vulnerable to label information in file order.

## What it does not support

- That natural emotional context caused the sequence models' higher scores.
- That the model generalizes to spontaneous speech, other languages, or speakers outside RAVDESS.
- A psychological claim about emotion-to-emotion transitions from the reported chi-square test.
- Exact reproduction of the metrics from this output bundle alone; training, feature extraction, split-generation code, fold-level predictions for all models, and environment specifications are absent.
- Why the per-class metrics table covers 2,308 examples while the feature set contains 2,452.

## Next evaluation

Rebuild the sequence experiment with window construction that prevents file position or neighboring labels from revealing the target. Define and document the sampling procedure before training, preserve actor-held-out splits, and compare against the same acoustic SVM baseline. Report fold-level results and uncertainty. For transition statistics, use a method that accounts for dependence between adjacent pairs and explain how the corpus ordering is handled.
