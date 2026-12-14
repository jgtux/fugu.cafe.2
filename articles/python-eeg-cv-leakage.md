---
title: "Data Science: how much of an EEG accuracy is the cross-validation?"
date: 2026-12-14
description: "One EEG dataset, one logistic regression, three ways to split it: 92% accuracy with epochs of the same patient on both sides, 57% when the patient is held out."
code: "https://github.com/jgtux/eeg-dementia-leakage/tree/64ff2a5"
og_image: "/images/eeg-leakage-article.webp"
environment: "Linux x86_64, Python 3.14.10, scikit-learn 1.10.0, MNE 1.13.2, pyriemann 0.12"
---

![Per-class recall by protocol and the probability margin behind it](/images/eeg-leakage-article.webp)

## Introduction

I wanted to know how much of a reported EEG accuracy is the brain, and how
much is the way the table was split. The dataset has a published history of
high numbers, so I built the same pipeline twice: once with epochs of the
same patient on both sides of the split, once with the patient held out.

The question fits in one sentence: when a study reports 92% accuracy on three
diagnoses, what does the same code report when the split respects the patient?

## Epochs in a nutshell

A recording is a long signal. Cut it into 4 second windows, every 2 seconds,
and each window becomes a row. The diagnosis lives at the subject level, so
every window of one recording carries the same label.

```text
one recording -> 4 s window every 2 s -> one row each

sub-001  AD   298 epochs -> 298 rows
sub-003  AD   152 epochs -> 152 rows
sub-010  AD   644 epochs -> 644 rows
...
88 subjects, 35,166 rows, one label per subject
```

That is the whole problem. 88 recordings become 35,166 rows, and a shuffled
k-fold over rows puts windows of the same patient in training and test. The
model does not need to recognise the disease, only the patient.

The classes are 36 AD / 23 FTD / 29 CN. A predictor that always says AD
scores 0.41 plain accuracy and 0.33 balanced accuracy, so every number here
is a balanced accuracy.

## The data and the features

The data is [ds004504](https://openneuro.org/datasets/ds004504), resting
eyes-closed EEG from AHEPA University Hospital: 88 subjects, 19 channels at
500 Hz. It arrives band-passed at 0.4 to 50 Hz and referenced to A1-A2, with
no EOG, ECG or EMG channel, so there is nothing to regress artifacts out of. I
do not claim a from-raw pipeline.

Epoching gives 35,166 rows, 152 to 644 per subject. Each row has 190
features: five bands from 1 to 45 Hz across 19 channels, as band power
relative to the spectrum average and the same value as a log absolute. None
of these features is about the patient; all of them are about the window.

## Three splits, one pipeline

Every protocol below uses the same model, fitted inside each fold, and the
same metric. Only the partition changes.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold, StratifiedGroupKFold, LeaveOneGroupOut
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=2000, class_weight="balanced"),
)

splits = {
    # the leak: epochs of one subject land on both sides
    "naive_epoch": StratifiedKFold(n_splits=5, shuffle=True, random_state=0),
    "group_5fold": StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=0),
    "loso": LeaveOneGroupOut(),
}
```

Predictions are collected out of fold, averaged per subject, and only then
turned into one label per subject (mean of the epoch probabilities, then
argmax). A leave-one-subject-out test fold is a single subject carrying a
single label, so a per-fold metric there is either 0 or 1.

## The result

Balanced accuracy at the subject level, 88 subjects, chance 0.333:

| protocol | balanced acc | 95% CI | AUC |
|---|---:|---|---:|
| naive_epoch (leaky) | 0.918 | [0.855, 0.970] | 0.874 |
| group_5fold | 0.632 | [0.534, 0.730] | 0.699 |
| loso | 0.573 | [0.474, 0.677] | 0.703 |

Notice how the two honest protocols agree, 0.632 against 0.573, while the
leaky one sits 0.345 above LOSO. Chance is 0.333 and the LOSO interval barely
clears it.

## Where the leak acts

Per-class recall at the subject level:

| class | naive_epoch | group_5fold | loso |
|---|---:|---:|---:|
| AD (36) | 0.944 | 0.667 | 0.639 |
| FTD (23) | 0.913 | 0.435 | 0.391 |
| CN (29) | 0.897 | 0.793 | 0.690 |

<figure>
<img class="theme-light" src="/images/python-eeg-leakage/class_recall-light.svg" alt="Per-class recall by protocol and the probability margin behind it">
<img class="theme-dark" src="/images/python-eeg-leakage/class_recall-dark.svg" alt="Per-class recall by protocol and the probability margin behind it">
<figcaption aria-hidden="true">Per-class recall by protocol, and the probability given to the true diagnosis per subject</figcaption>
</figure>

Notice how the leak lifts every class, and lifts FTD most, from 0.39 to 0.91.
That is the reverse of a weak model: a weak model fails where the leaky one
fails too, while here the honest protocol is worst exactly where the leaky
protocol is best. The right panel shows the probability given to the true
diagnosis, 0.48 to 0.61, overlapping at every quantile. The gap is in the
argmax, not in the confidence.

## Does a better model fix it?

No. Five configurations on the same features and splits: the logistic
regression, a regularised random forest, regularised xgboost and two 50/50
probability blends.

| model | naive_epoch | loso | delta |
|---|---:|---:|---:|
| xgb_reg | 0.793 | 0.609 | +0.184 |
| ens_logreg_xgb | 0.894 | 0.599 | +0.296 |
| logreg | 0.918 | 0.573 | +0.345 |
| ens_logreg_rf | 0.904 | 0.563 | +0.340 |
| rf_reg | 0.762 | 0.554 | +0.208 |

Model choice moves the leaky column 0.156 and the honest column 0.055. The
regularised trees leak less because they memorise less, not because they
generalise better. McNemar on the 88 paired LOSO decisions gives p = 0.73 for
the best blend against the logistic regression.

## Does a different representation fix it?

No. The next representation was the Riemannian tangent space: one 19 x 19
covariance per epoch, mapped to the tangent space at the Riemannian mean of
the training epochs, flattened to 19 * 20 / 2 = 190 numbers.

```python
from pyriemann.tangentspace import TangentSpace

ts = TangentSpace(metric="riemann")
ts.fit(covs[train])                  # training rows of this fold only
X_train = ts.transform(covs[train])
X_test = ts.transform(covs[test])
```

| model | naive_epoch | loso | delta | FTD recall |
|---|---:|---:|---:|---:|
| riemannian | 0.958 | 0.598 | +0.360 | 0.478 |
| band-power logreg | 0.918 | 0.573 | +0.345 | 0.391 |

The tangent space keeps the honest ceiling at 0.598 (15 decisions one way, 14
the other, p = 1.0) and lifts the leaky number to 0.958, the biggest delta in
the study. It buys FTD recall, 0.391 to 0.478, and pays with AD, 0.639 to
0.556. The aggregate hides the trade.

## The null

One more check: shuffle the diagnosis across subjects five times and rerun
group_5fold. Null mean 0.334 (sd 0.072, range 0.263 to 0.436) against 0.632 on
the real labels. Five shuffles is a sanity check, not a p-value, and it says
the honest protocol is not finding structure in noise.

## What the literature already said

Miltiadous et al., *Diagnostics* 11(8):1437 (2021), on 28 of these 88
subjects, compared 10-fold cross-validation over epochs against
leave-one-patient-out on the same data: 96% for kNN under 10-fold, 77 to
78.5% under leave-one-patient-out. The authors say it themselves: the k-fold
number is inflated because epochs of the same subject were in both sets. The
2023 dataset paper and DICE-net then report 71 to 77% and 83% under
leave-one-subject-out, and raw-signal deep nets at 41 to 54%.

So the trap is published, twice, on this cohort, and a default
`cross_val_score` still shuffles rows.

## Notes

This is not a claim that EEG cannot detect dementia. 0.57 to 0.61 is a linear
baseline on 190 band powers with 88 subjects, and the intervals are wide: the
LOSO interval is [0.474, 0.677]. That uncertainty is the finding, not a
weakness of the analysis.

There is no artifact rejection. The recordings arrive already filtered, and
there are no EOG, ECG or EMG channels to regress out. The feature table is 131
MB and the raw data 2.83 GB, both reproducible with one command each.

Every number in this article comes from files in `outputs/` in the
repository, and the study, the figures and the decision log are there too.

## Conclusion

One feature table, one logistic regression, and the only thing that changes
is the split. Respecting the patient costs 0.34 of balanced accuracy, and the
gap does not close for any estimator or representation I tried. If everything
is OK, the rule is the simple one: every row of a patient stays on one side of
the split, and the interval goes next to the estimate.
