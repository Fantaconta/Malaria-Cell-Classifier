# Malaria Cell Classifier

A machine-learning model that looks at microscope images of single blood cells and flags the ones that probably contain malaria parasites (**Parasitized** vs **Uninfected**), so technicians can review suspicious samples first.

**Goal:** catch as many infected cells as possible. A missed infection costs more than a false alarm, so **recall leads the evaluation**.

> This is a screening aid for a one-week case study. It is **not** a diagnostic device and has not been validated for clinical use.

## Repository contents

| File | What it is |
|---|---|
| `Malaria_Cell_Classifier.ipynb` | The whole pipeline in one notebook: data subset, patient-grouped split, ResNet18 baseline and fine-tuning, recall-first evaluation, threshold tuning, model export, Gradio demo, report draft |
| `Malaria_Cell_Classifier_Results_Presentation.pptx` | 15-slide presentation of the baseline run: problem, data, method, training curves, test results, error analysis, uncertainty, limitations and recommendation |
| `Malaria_Screening_Upgrade_Pipeline.ipynb` | One notebook with two parts on the **same data and the same split**: Part A reproduces the baseline recipe, Part B fine-tunes that trained model further (progressive unfreezing, recall-weighted loss, test-time augmentation, safer threshold). Ends with a side-by-side comparison on the identical test images |
| `Malaria_Recall_Booster.ipynb` | Improved variant aimed at raising and stabilising recall: progressive unfreezing, more data, recall-weighted loss, test-time augmentation, a safer threshold and multi-seed evaluation (see below) |
| `Case_Study_Malaria_Cell_Classifier.pptx` | The case-study brief and one-week plan |

## Data

- **Dataset:** NIH *Cell Images for Detecting Malaria*, public on Kaggle: <https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria>
- **Size:** 27,558 Parasitized and 27,558 Uninfected images (already cropped to single cells).
- **Subset used:** a random, balanced sample of 4,000 images (2,000 per class), covering about 200 distinct patients.
- **The data is not stored in this repo.** It is too large for GitHub (the full download is about 350 MB, and GitHub rejects files over 100 MB), and the notebook does not need it here. The notebook reads it from Kaggle when it runs.

## How to run it (Kaggle, the setup used for this project)

1. Download `Malaria_Cell_Classifier.ipynb` from this repo.
2. On kaggle.com, create a new notebook and choose **File → Import Notebook** to upload it.
3. In the right sidebar click **Add Input**, search for *Cell Images for Detecting Malaria* (by iarunava), and add it. The dataset then appears under `/kaggle/input/`. **Nothing needs downloading or unzipping.** The notebook finds the images automatically.
4. Under **Settings → Accelerator**, choose **GPU T4 x2**.
5. In **Session options**, turn **Internet** on. This is needed to download the pretrained ResNet18 weights. If the weights cannot be downloaded the notebook stops with an error instead of training from random weights.
6. GPU and Internet both require a phone-verified Kaggle account.
7. Use **Run → Run All**. Training takes roughly 10 to 20 minutes on a GPU.
8. Outputs are written to `/kaggle/working`: the best checkpoint, a TorchScript export, `model_config.json` (includes the chosen threshold), `metrics.json` and `report.md`.

**Running on Google Colab instead:** use a GPU runtime, add your Kaggle credentials as Colab secrets `KAGGLE_USERNAME` and `KAGGLE_KEY` (or upload `kaggle.json` when asked), and run all cells. The notebook downloads the dataset itself. To use a copy you already have, set `DATA_DIR` to its folder before running the notebook.

## What the notebook does

Follows the one-week plan from the case-study deck:

1. **Setup and data.** Finds the dataset, samples a balanced subset and prints the class balance.
2. **Data pipeline.** Splits about 70% train, 15% validation and 15% test, stratified by class and **grouped by patient** (read from the filename), so no patient appears in more than one split. This avoids leakage, which would make the scores look better than they are. Images are resized to 128x128 and augmented (flips, rotation, mild colour changes). One batch is displayed as a check.
3. **Baseline model.** Starts from ResNet18 pretrained on ImageNet, replaces the final layer with a single output, and trains only that layer with the rest frozen.
4. **Fine-tuning.** Unfreezes the last residual block at a lower learning rate, uses early stopping on validation loss, and keeps the best checkpoint.
5. **Evaluation.** Reports recall, precision, F1, specificity, ROC AUC, the confusion matrix and the precision-recall curve. The decision threshold is chosen **on the validation set only**: the highest threshold that still reaches the target recall (95% by default). The test set is then used once. The notebook also shows the wrong predictions, with missed infections first.
6. **Demo and export.** Saves the weights, a TorchScript model and the threshold, and launches an optional Gradio demo.
7. **Report.** Generates a draft one-page report from the measured numbers. The final recommendation to the technical lead is left for the author to write after reviewing the results.

## Results

One run on Kaggle (GPU T4 x2), ResNet18, 4,000-image subset. Numbers below were read from the notebook output of that run, so re-running will give slightly different values.

**Split** (grouped by patient): train 2,972 images (142 patients), validation 621 (29 patients), test 407 (29 patients). The test set is 32.7% parasitized (133 infected, 274 uninfected). The class mix differs between splits because whole patients are kept together.

**Training.** The head-only stage reached about 0.84 validation accuracy. After fine-tuning the last block, the best checkpoint (epoch 5 of fine-tuning, validation loss 0.184) reached 0.944 validation accuracy and 0.934 recall at threshold 0.5. Validation loss rose after that, so early stopping ended training at epoch 8.

**Threshold.** The validation-selected threshold for 95% recall was **0.25** (validation recall 0.952).

**Held-out test set (n = 407, 133 infected):**

| | Recall | Precision | F1 | Specificity | AUC | Missed (FN) | False alarms (FP) |
|---|---|---|---|---|---|---|---|
| Threshold 0.50 | 0.917 | 0.938 | 0.928 | 0.971 | 0.986 | 11 | 8 |
| **Threshold 0.25 (chosen)** | **0.940** | 0.906 | 0.923 | 0.953 | 0.986 | **8** | 13 |

**How to read this**
- **The 95% recall target was not met on the test set.** The tuned threshold gave 94.0% (125 of 133 infected cells caught, 8 missed). With only 133 infected cells the 95% confidence interval for that recall is roughly 89% to 97%, so the result is consistent with, but does not demonstrate, a 95% recall.
- The model ranks cells well (AUC 0.986). Lowering the threshold from 0.5 to 0.25 caught 3 more infections at the cost of 5 more false alarms.
- **Error review.** Several missed infections look like clean, unremarkable cells with a probability near 0, and some come from the same patients (for example C49 and C50 twice each). Some false alarms show a dark spot that looks like a parasite and may be label errors. This was judged by eye from the gallery and has not been checked by an expert.
- Precision depends on how common infection is. The test set is 32.7% infected, so precision in a real lab with a different infection rate will differ.

**Recommendation.** Not ready to pilot as a stand-alone tool. It could be piloted only as a prioritisation aid with every sample still reviewed by a technician, after re-checking recall on a larger, locally collected labelled set. Next steps: train on the full dataset, repeat with several different random splits to get a stable recall estimate, and have an expert review the missed infections.

## Malaria Recall Booster (improved variant)

`Malaria_Recall_Booster.ipynb` is a separate notebook that tries to push recall higher and make the estimate more trustworthy. It runs the same way on Kaggle (attach the dataset, GPU on, Internet on, Run All). Changes versus the baseline notebook:

- **Progressive unfreezing in three stages.** Head only, then add `layer4`, then add `layer3`. Each stage has its own learning rates and cosine decay, and frozen BatchNorm layers stay in eval mode.
- **More data.** 5,000 images per class (10,000), still grouped by patient.
- **Recall-aware loss.** Infected cells are weighted 1.5x so a miss costs more than a false alarm.
- **Checkpoint chosen by validation average precision**, not validation loss.
- **Stronger augmentation, mixed precision, and test-time augmentation** over four flips.
- **Safer threshold.** Tuned on validation for 97% recall, a margin above the 95% goal.
- **Several seeds.** Three independent runs (new subset and patient split each time), reported with mean, spread, and 95% confidence intervals for recall, plus a pooled estimate.

It writes `recall_booster_*` files (model, TorchScript, config, metrics JSON and a report) to the output folder. **No results from this notebook are recorded here yet.** Run it, then compare its test recall and confidence intervals with the baseline above. The two are not directly comparable because the data size, image size and splits differ.

## How this was built

- The notebook was written with help from Claude Code, an AI coding assistant, and tested end to end on **synthetic placeholder images** to check that the code runs. The assistant never had access to the real dataset, and no real-data result was produced outside the author's own Kaggle run.
- The author ran the notebook on Kaggle with the real dataset attached and reviews the results.

## Limitations

- **One dataset, one imaging setup.** Performance on other labs, microscopes, stains or smear types is unknown. Validate on the lab's own images before any pilot.
- **Pre-cropped cells.** Real slides need a cell detector before this model can be used.
- **Small test set.** 407 test images (133 infected, 29 patients) means recall has a wide confidence interval, so report it as a range and not a single number.
- **Subset only.** 4,000 of about 55,000 images were used, for speed.
- **Label quality.** Labels come from the dataset's annotators and may contain errors.
- **No clinical validation.** There is no prospective study, and it does not identify parasite species or stage.
- **Human review stays mandatory.** The model prioritises samples for technicians and does not replace them.
