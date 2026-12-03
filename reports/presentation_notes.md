# EmotionChain: review notes

## Protocol

- RAVDESS feature bundle: 2,452 utterances, 24 actors, eight emotion classes.
- Evaluation: leave one actor out, with scaling fit on training actors in each fold.
- Sequence setup: six prior utterances predict the next label; this yields 2,308 targets because six starting positions per actor are not targets.

## What the scores say

The 425-feature SVM ablation reports 61.80% ± 8.11% (RBF, C=10, gamma=`scale`). A second SVM configuration reports 58.45% ± 9.27% (RBF, C=10, gamma=0.005, class-weighted). These are different SVM settings.

The saved sequence summaries report 64.9% ± 11.5% for the BiLSTM and 68.1% ± 9.4% for the ensemble. The report lists BiLSTM weighted F1 as 0.633, while its pooled per-class table gives 0.649; the aggregation difference needs confirmation. The ensemble CSV contains 24 actor rows and gives mean weighted F1 0.668. These sequence results are exploratory because the file order groups emotions and sequence windows may use that structure. Also, the SVM ablation uses a different set of test rows, so it is not a matched comparison.

## Transition analysis

After sorting by actor and filename, 2,122 of 2,428 adjacent pairs match in emotion (0.874, about 0.875). This reflects the RAVDESS recording order. The earlier chi-square test treated overlapping pairs as independent; its p-value is unreliable and should not be used to make a claim about emotional dynamics.

## Reproduction status

The repository includes source notebooks, precomputed features, saved artifacts, and analysis notes. It does not include raw audio or the historical package lockfile. Set `RAVDESS_ROOT` to the unpacked dataset directory and use `requirements.txt` to prepare an environment. Exact historical numbers have not been regenerated from the cleaned notebooks.
