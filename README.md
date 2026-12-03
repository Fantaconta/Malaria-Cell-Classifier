# Malaria Cell Classifier

A machine-learning model that looks at microscope images of single blood cells and flags the ones that probably contain malaria parasites (**Parasitized** vs **Uninfected**), so technicians can review suspicious samples first.

**Goal:** catch as many infected cells as possible. A missed infection costs more than a false alarm, so **recall leads the evaluation**.

> This is a screening aid for a one-week case study. It is **not** a diagnostic device and has not been validated for clinical use.

## Repository contents

| File | What it is |
|---|---|
| `Malaria_Cell_Classifier.ipynb` | The whole pipeline in one notebook: data subset, patient-grouped split, ResNet18 baseline and fine-tuning, recall-first evaluation, threshold tuning, model export, Gradio demo, report draft |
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

> **Not yet filled in.** The final run on the real data has not been recorded here. After a complete run, add the test-set recall, precision, F1, number of missed infections and the chosen threshold from `metrics.json` / `report.md`.

## How this was built

- The notebook was written with help from Claude Code, an AI coding assistant, and tested end to end on **synthetic placeholder images** to check that the code runs. The assistant never had access to the real dataset, and no real-data result was produced outside the author's own Kaggle run.
- The author ran the notebook on Kaggle with the real dataset attached and reviews the results.

## Limitations

- **One dataset, one imaging setup.** Performance on other labs, microscopes, stains or smear types is unknown. Validate on the lab's own images before any pilot.
- **Pre-cropped cells.** Real slides need a cell detector before this model can be used.
- **Small test set.** About 600 test images means recall has a wide confidence interval, so report it as a range and not a single number.
- **Subset only.** 4,000 of about 55,000 images were used, for speed.
- **Label quality.** Labels come from the dataset's annotators and may contain errors.
- **No clinical validation.** There is no prospective study, and it does not identify parasite species or stage.
- **Human review stays mandatory.** The model prioritises samples for technicians and does not replace them.
