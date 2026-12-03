hello!

this is the work of Kristelle and Elia for CSC173 Fine Tuning CNN activity. Enjoyyyyy!
# Fine-Tuning a Pretrained CNN (MobileNetV2) on TensorFlow Flowers

**Course:** CSC173 — Deep Learning / Computer Vision Group Activity  
**Group:** Group 10 (`Group10_FineTuning.ipynb`)  
**Members:** Elia Fel Bado (Driver & Navigator), Kristelle Ybanez (Experimenter & Reporter)

---

## Overview

This repository contains our group activity notebook exploring **transfer learning** and **two-stage fine-tuning** using a pretrained **MobileNetV2** convolutional neural network on the **TensorFlow Flowers** dataset. Starting from ImageNet weights, we train a lightweight classification head (Stage 1), benchmark four optimizers, analyze intentional overfitting vs. regularization, systematically tune fine-tuning hyperparameters across 13 trials (Stage 2), and evaluate our best validation model once on a held-out test set.

### Key Results at a Glance

| Metric | Value |
|---|---|
| **Dataset** | TensorFlow Flowers (3,670 RGB images, 5 classes, resized to `160×160`) |
| **Split (Stratified)** | 70% Train (`2,568`) / 15% Validation (`551`) / 15% Test (`551`) |
| **Majority-Class Baseline** | **24.5%** (`dandelion`, 898 / 3,670 images) |
| **Best Validation Accuracy** | **89.1%** (Trial 6: top 30 layers unfrozen, Adam `1e-5`, 8 epochs) |
| **Official Test Accuracy** | **90.2%** (evaluated strictly once on the locked test split) |

---

## Dataset & Preprocessing

The notebook automatically downloads `flower_photos.tgz` (~220 MB) containing 3,670 photos across five classes:

| Class | Total Images | Validation (15%) | Test (15%) |
|---|---:|---:|---:|
| `daisy` | 633 | 95 | 95 |
| `dandelion` | 898 | 135 | 135 |
| `roses` | 641 | 96 | 96 |
| `sunflowers` | 699 | 105 | 105 |
| `tulips` | 799 | 120 | 120 |
| **Total** | **3,670** | **551** | **551** |

- **Stratified Split:** Fixed random seed (`SEED = 173`) ensures identical class proportions across train, validation, and test sets with zero overlap.
- **Input Pipeline:** `tf.data` decodes JPEGs, resizes to `160×160`, caches decoded `uint8` tensors in memory, shuffles training data, batches at `BATCH = 32`, casts to `float32`, and prefetches with `AUTOTUNE`.

---

## Model Architecture

```text
Input (160×160×3)
  → Data Augmentation (RandomFlip horizontal, RandomRotation 0.1, RandomZoom 0.1)
  → Rescaling to [−1, 1]
  → MobileNetV2 Base (ImageNet weights, include_top=False, BatchNorm in inference mode)
  → GlobalAveragePooling2D (5×5×1280 → 1280)
  → Dropout(0.2)
  → Dense(5, activation="softmax")
```

- **Total Parameters:** `2,264,389`
- **Stage 1 Trainable Parameters (Frozen Base):** `6,405` (`0.28%` of total weights)
- **Stage 2 Trainable Parameters (Top 30 Layers Unfrozen):** `1,532,805`

---

## Notebook Walkthrough & Findings

### 1. Stage 1 — Feature Extraction, Optimizer Race & Overfitting Study (Part 2)

1. **Optimizer Race (15 epochs at $\text{lr} = 10^{-3}$ on extracted 1,280-D features):**
   - **Adam** reached the lowest validation loss (`0.301` at epoch 8) with better late-epoch stability than **RMSprop** (`0.303` best, `0.342` at epoch 15), while **SGD + momentum (0.9)** (`0.311` at epoch 15) dramatically outperformed plain **SGD** (`0.504` at epoch 15).
2. **Intentional Overfitting vs. Regularization (10 photos/class = 50 images, 920K-param head):**
   - Without regularization, validation loss bottomed out at `0.921` (epoch 5) and climbed while training accuracy hit ~100% (memorization).
   - Adding **Dropout (0.5) + EarlyStopping (patience 10)** lowered best validation loss to `0.756` (epoch 11), though still far behind training on all 2,568 images (`0.301`)—demonstrating that regularization helps, but more data and augmentation matter even more.
3. **Full-Model Stage 1 Warmup:**
   - Trained the 5-class head for 5 epochs with `Adam(1e-3)` and data augmentation, saving `warmup.weights.h5` so every fine-tuning trial started from identical Stage 1 weights.

### 2. Stage 2 — Fine-Tuning Challenge (Part 3)

We ran **13 systematic fine-tuning trials** varying `unfreeze` (`20`, `30`, `60`, `100`), `optimizer` (`adam`, `rmsprop`), `lr` (`1e-5`, `2e-5`, `3e-5`), `epochs` (`8`, `10`), and `early_stopping` (`True`, `False`):

| Trial | Unfreeze | Optimizer | LR | Epochs Run | Early Stop | Trainable Params | Val. Acc. | Val. Loss |
|---:|---:|---|---:|---:|---|---:|---:|---:|
| **6** *(Entry)* | **30** | **adam** | **1e-05** | **8** | **False** | **1,532,805** | **0.891** | **0.323** |
| 13 | 20 | adam | 1e-05 | 8 | False | 1,212,485 | 0.891 | 0.313 |
| 3 | 30 | adam | 3e-05 | 8 | True | 1,532,805 | 0.889 | 0.305 |
| 11 | 30 | adam | 2e-05 | 8 | False | 1,532,805 | 0.887 | 0.314 |
| 2 | 60 | adam | 1e-05 | 3 | True | 1,962,117 | 0.886 | 0.342 |
| 8 | 60 | adam | 3e-05 | 10 | False | 1,962,117 | 0.886 | 0.324 |
| 7 | 30 | adam | 3e-05 | 10 | False | 1,532,805 | 0.884 | 0.317 |
| 9 | 100 | adam | 3e-05 | 10 | False | 2,174,789 | 0.884 | 0.330 |
| 4 | 30 | rmsprop | 1e-05 | 3 | True | 1,532,805 | 0.882 | 0.348 |
| 1 | 30 | adam | 1e-05 | 3 | True | 1,532,805 | 0.880 | 0.347 |
| 5 | 30 | adam | 1e-05 | 3 | True | 1,532,805 | 0.880 | 0.351 |
| 10 | 30 | adam | 1e-05 | 10 | False | 1,532,805 | 0.880 | 0.322 |
| 12 | 60 | adam | 1e-05 | 8 | False | 1,962,117 | 0.877 | 0.322 |

- **Main Takeaway:** Unfreezing a moderate slice of high-level layers (`20–30` layers) with a gentle learning rate (`1e-5` to `3e-5`) outperformed unfreezing `60–100` layers, adapting flower-specific representations without destabilizing earlier general visual filters.

### 3. Official Test Evaluation & Confusion Matrix (Part 4)

Evaluating our winning entry (**Trial 6**) once on the locked 551-image test set achieved **90.2% test accuracy** (close to its **89.1%** validation accuracy, confirming strong generalization):

| Class | Precision | Recall |
|---|---:|---:|
| `daisy` | 0.912 | 0.874 |
| `dandelion` | 0.921 | 0.948 |
| `roses` | 0.875 | 0.875 |
| `sunflowers` | 0.925 | 0.933 |
| `tulips` | 0.874 | 0.867 |

- **Most Common Confusion:** `roses → tulips` (9 test photos), typically involving closed rosebuds or distant shots whose petal silhouettes closely resemble tulips.

### 4. Curve-Reading Gallery Diagnostics (Part 5)

Comparing six reference training/validation loss curves highlights core transfer-learning failure modes and best practices:
- **Recipe A (Top 30 layers, Adam $10^{-5}$):** *Good fit* — smooth Stage 2 improvement without divergence.
- **Recipe B (All layers, Adam $10^{-5}$):** *Mild overfitting* — steeper training loss drop, flat validation loss.
- **Recipe C (All layers, Adam $10^{-3}$):** *Learning rate too big* — validation loss spikes immediately when fine-tuning begins, damaging pretrained features.
- **Recipe D (Top 30 layers, SGD + momentum $10^{-5}$):** *Underfitting / learning too slowly* — flat Stage 2 curves from tiny non-adaptive updates.
- **Recipe E (Like A, 10 photos/class):** *Overfitting* — training loss plunges near zero while validation loss stalls high and rises.
- **Recipe F (From scratch, all layers, Adam $10^{-3}$, 10 epochs):** *Underfitting / learning too slowly* — starts at $\ln(5) \approx 1.60$ and fails to generalize without ImageNet pretraining.

---

## How to Run

### Option 1: Google Colab (Recommended)
1. Open `Group10_FineTuning.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Enable a GPU runtime: **Runtime → Change runtime type → T4 GPU**.
3. Run cells sequentially from top to bottom (**Runtime → Run all**). Note that Part 4a is designed to evaluate `test_ds` **once** (`TEST_RUNS == 1`).

### Option 2: Local Environment
```bash
pip install tensorflow numpy matplotlib
jupyter notebook Group10_FineTuning.ipynb
```

---

## Group Contributions

- **Driver (Bado):** Implemented the missing `# TODO` code blocks and executed the training and evaluation pipelines.
- **Navigator (Bado):** Reviewed instructions and verification checks (`Check: True`), caught issues early, and verified output consistency.
- **Experimenter (Ybanez):** Designed and ran the 13 fine-tuning trials, selected Trial 6 as the official entry, and resolved an `AssertionError` in Trial 5 by capping fine-tuning epochs within the allowed maximum of 10.
- **Reporter (Ybanez):** Documented experimental findings, analyzed the confusion matrix and precision/recall metrics, and compiled the leaderboard entry (**90.2%** test accuracy).
