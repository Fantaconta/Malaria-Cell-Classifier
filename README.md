# Malaria Cell Classifier

Transfer-learning screening aid that flags blood-cell images likely to contain malaria parasites (**Parasitized** vs **Uninfected**), so technicians can review suspicious samples first. Recall leads the evaluation: a missed infection costs more than a false alarm. It is a prioritisation aid, not a diagnostic device.

## Contents
| File | What it is |
|---|---|
| `Malaria_Cell_Classifier.ipynb` | Full pipeline: data subset, patient-grouped split, ResNet18 baseline and fine-tune, recall-first evaluation, threshold tuning, export, Gradio demo, report draft |
| `Case_Study_Malaria_Cell_Classifier.pptx` | Case-study brief and one-week plan |

## How to run
1. Open the notebook in Google Colab and choose a GPU runtime.
2. Add Kaggle credentials as Colab secrets `KAGGLE_USERNAME` and `KAGGLE_KEY` (or upload `kaggle.json` when prompted).
3. Run all cells (on Kaggle: attach the dataset, set GPU and Internet on, then Run All; the dataset is found automatically). The notebook downloads [NIH Malaria Cell Images](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria), samples 2,000 images per class, trains, evaluates, and writes `best_resnet18.pt`, a TorchScript export, `model_config.json` (includes the chosen threshold), `metrics.json` and `report.md` to `/content/malaria`.

## Design choices
- **Patient-grouped split.** Patient id comes from the filename prefix, so no patient appears in more than one of train, validation and test. This avoids optimistic metrics from leakage.
- **Threshold tuned on validation only.** It is the highest threshold that still reaches the target recall (default 95%). The test set is used once.
- **Limitations.** Single dataset and imaging setup, pre-segmented cells, small test set (report recall as a range). Validate on local lab images before any pilot.

## Status
The notebook has been smoke-tested end to end on synthetic images only. No real-data results are included yet, so run it on the Kaggle data and review the numbers before drawing conclusions.
