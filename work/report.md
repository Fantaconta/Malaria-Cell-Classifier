# Malaria Cell Classifier: one-page report

**Purpose.** Screening aid that flags blood-cell images likely to contain malaria parasites so technicians review them first. Not a diagnostic device.

**Data.** NIH Malaria Cell Images (Kaggle). Balanced subset of 80 images (40 per class). Split ~70/15/15 stratified by class and **grouped by patient**, so no patient appears in more than one split.

**Approach.** Pretrained ResNet18 (ImageNet), final layer replaced by a single logit. Stage 1: backbone frozen, head trained. Stage 2: last residual block unfrozen at a lower learning rate, early stopping on validation loss, best checkpoint kept. Augmentation: flips, rotation, mild colour jitter. Input 128x128.

**Threshold.** Chosen on the validation set as the highest value reaching recall >= 95%: **0.58**.

**Results (held-out test set, n = 12).**

| | Recall | Precision | F1 | Missed (FN) | False alarms (FP) |
|---|---|---|---|---|---|
| Threshold 0.50 | 1.000 | 0.545 | 0.706 | 0.0 | 5.0 |
| Tuned threshold 0.58 | 1.000 | 1.000 | 1.000 | 0.0 | 0.0 |

ROC AUC 1.000.

**Limitations.**
- One dataset from one source (thin smears, one staining and imaging setup). Performance on other labs, microscopes, stains or smear types is unknown.
- Images are pre-segmented single cells. Real slides need a cell detector first.
- Test set is small: recall has a wide confidence interval (0.0 misses out of 6.0 positives). Report it as a range, not a point value.
- Subset used for speed; the full dataset may improve results.
- Labels come from the dataset's annotators and may contain errors.
- No prospective, clinical or per-parasite-species validation.

**Recommendation for the technical lead.** *(write after reviewing results: e.g. pilot as a prioritisation aid only if recall meets the agreed minimum on a local validation set; keep technician confirmation mandatory.)*
