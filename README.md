# EmotionChain

EmotionChain is a semester project on speech emotion recognition using the Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS). It compares acoustic-feature classifiers with sequence models evaluated across held-out speakers.

## Research question

Can information from nearby utterances improve emotion classification beyond acoustic features from an individual utterance, when evaluation holds out each speaker in turn?

## Dataset and evaluation

The supplied feature set contains 2,452 RAVDESS utterances from 24 actors and eight emotion labels. The reported evaluation is leave-one-actor-out (LOAO): each fold holds out one actor for testing and trains on the remaining actors. This reduces the risk that a model scores well by learning speaker-specific voice characteristics. It does not address every source of bias or guarantee generalization to other datasets.

The sequence experiments use windows of six utterances. A later audit found that RAVDESS files are arranged by emotion within actor/session groups. In this ordering, the next label matches the current label with probability 0.875. Sequence windows therefore contain label information from the recording layout. The sequence-model results below should be treated as exploratory and are not evidence that natural emotional dynamics improve recognition.

A chi-square test on adjacent label transitions was also reported. Since adjacent pairs overlap and labels are arranged by the recording protocol, treating all pairs as independent does not provide a reliable inferential p-value. The transition analysis is descriptive; it should not be used to make a claim about psychological emotion transitions.

## Results

| Model | Reported LOAO accuracy | Weighted F1 | Interpretation |
|---|---:|---:|---|
| Metadata baseline | 15.3% ± 0.4% | 0.072 | Reference baseline |
| MFCC-40 + SVM | 51.6% ± 9.8% | 0.498 | Acoustic-feature baseline |
| Full 425-feature SVM | 61.8% ± 8.1% in ablation CSV; 58.45% ± 9.27% in model-comparison CSV | 0.606 in ablation CSV | Non-sequence comparator; reported accuracy conflicts across files |
| Enhanced BiLSTM | 64.9% ± 11.5% | 0.633 | Sequence result; potentially affected by file ordering |
| Transformer (A3) | 68.0% ± 9.4% | 0.665 | Sequence result; potentially affected by file ordering |
| Soft-voting ensemble (A5) | 68.1% ± 9.4% | 0.668 | Sequence result; potentially affected by file ordering |

The SVM does not use cross-utterance windows, so it is the appropriate comparator for a primary result. However, the two supplied CSVs report different accuracies for the full-feature SVM (61.80% and 58.45%). The discrepancy must be resolved against fold-level predictions before either number is presented as the final score. Sequence scores are retained for transparency, with the ordering caveat above; current files do not quantify how much of their apparent gain is explained by ordering.

The per-class metrics table sums to 2,308 examples, fewer than the 2,452 utterances stated for the feature set. The available files do not explain the difference.

## Model details

The enhanced BiLSTM uses 425-dimensional features, six-utterance windows, three bidirectional LSTM layers with 320 hidden units, scaled dot-product attention, and an eight-class output. The recorded training setup includes AdamW, OneCycleLR, class-weighted cross-entropy, label smoothing, and Mixup. These details describe the saved experiment; the training code is not included here for independent verification.

## Repository contents

- `data/`: extracted feature matrix, metadata, and label encoder; no raw RAVDESS audio
- `models/`: saved SVM and BiLSTM model artifacts and scalers
- `results/`: reported aggregate and per-class evaluation tables
- `figures/`: plots used to summarize the experiments
- `reports/project_report.html`: visual project report
- `reports/ieee_latex_tables.tex`: LaTeX table snippets
- `reports/presentation_notes.md`: concise notes on methods and limitations
- `METHODS_AND_LIMITATIONS.md`: evaluation caveat and follow-up design

## Reproducibility

This repository is an output bundle, not a complete runnable implementation. It does not include the feature-extraction pipeline, training/evaluation scripts, environment lockfile, or raw audio. The saved artifacts and tables allow inspection of selected outputs but are not enough to reproduce the reported cross-validation from scratch. The example model files are Python pickle/PyTorch artifacts; the pickle files should only be loaded from a trusted source.

A follow-up evaluation should construct sequence windows so that window position does not reveal the target label, then rerun actor-held-out evaluation. The split and window construction should be documented and checked in code. Any transition analysis should account for dependence between adjacent observations and for the dataset's recording order.

## Dataset citation

Livingstone, S. R., and Russo, F. A. (2018). The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS). *PLOS ONE*, 13(5), e0196391. https://doi.org/10.1371/journal.pone.0196391
