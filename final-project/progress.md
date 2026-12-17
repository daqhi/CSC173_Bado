# Training Progress Report: Philippine Road Sign Recognition & Driver Warning System

**Course:** CSC173 Intelligent Systems Final Project  
**Student:** Elia Fel P. Bado (2022-0427)  
**Institution:** Mindanao State University - Iligan Institute of Technology  
**Semester:** AY 2026-2027, Semester 1  
**Date:** December 12, 2026  
**Overall Status:** Baseline YOLOv8s Training, Test Evaluation & Driver Warning Prototype Complete

---

## 1. Executive Summary

Baseline training of the **YOLOv8s** Philippine road sign detector has been completed for **20 epochs** on Google Colab (NVIDIA Tesla T4 GPU) in **10.1 minutes** (0.169 hours) using the 10-class `75%-FINAL-Philippine-Traffic-Sign` dataset (2,020 images). On the held-out test split (202 images, 222 sign instances), the best checkpoint achieved **97.04% mAP@0.5**, **79.74% mAP@0.5:0.95**, **90.12% Precision**, and **93.89% Recall** at **14.10 ms/image (~70.9 FPS)**. The trained detector has also been integrated into the `DriverWarningSystem` prototype (OpenCV bounding boxes, warning banner, TTS voice alerts, and 4.0-second per-class cooldown suppression) and verified on held-out test samples. Remaining work focuses on extended training convergence, hard-negative reduction, real Philippine dashcam evaluation, and edge-ready offline audio deployment.

---

## 2. Project Milestone Status

| Milestone | Status | Summary |
| :--- | :--- | :--- |
| Environment & Dataset Setup | **Completed** | Installed `ultralytics`, `roboflow`, `gTTS`; downloaded 2,020-image YOLOv8 dataset (v2, 10 classes). |
| Baseline YOLOv8s Training (20 Epochs) | **Completed** | Fine-tuned COCO-pretrained `yolov8s.pt` with `fliplr=0.0`; saved `best.pt` (22.5 MB). |
| Quantitative Evaluation & Error Analysis | **Completed** | Evaluated on val (404 imgs) and test (202 imgs) splits; generated loss curves, confusion matrix, PR/F1 curves. |
| Driver Warning Prototype (`DriverWarningSystem`) | **Completed** | Verified OpenCV visual overlays, `gTTS` voice warnings, and 4.0s per-class cooldown on 4 test scenes. |
| Real Dashcam / Live Webcam Testing | **Pending** | `process_video()` implemented; requires testing on moving Philippine dashcam footage (day/night/rain). |
| Model Refinement & Edge Optimization | **Pending** | Extend to 40–50 epochs, add hard-negative frames, switch to offline TTS (`pyttsx3`), and benchmark edge export. |
| GitHub Pages Deployment | **Pending** | Export final `.ipynb` / HTML report and replace placeholder repository and GitHub Pages URLs. |

---

## 3. Dataset & Training Configuration

### Dataset Summary (`75%-FINAL-Philippine-Traffic-Sign`, v2)
* **Source:** Roboflow Universe (`ateneo-csci11803`, CC BY 4.0), exported in YOLOv8 format.
* **Splits:** 1,414 Train (70%) / 404 Validation (20%, 463 instances) / 202 Test (10%, 222 instances) — 0 corrupt images, 0 background-only images.
* **Classes (10):** `50kph_speed_limit`, `60kph_speed_limit`, `80kph_speed_limit`, `bike_lane`, `no_left_turn`, `no_parking`, `no_right_turn`, `no_uturn`, `pedestrian_crossing`, `pwd_crossing`.

### Model & Training Setup
* **Architecture:** COCO-pretrained `YOLOv8s` (349/355 pretrained weights transferred; fused model: 72 layers, 11,129,454 parameters, 28.5 GFLOPs).
* **Hardware & Stack:** Google Colab NVIDIA Tesla T4 (14,913 MiB VRAM; peak usage ~4.19 GB), Python 3.13.16, PyTorch 2.14.1+cu130, Ultralytics 8.4.226, AMP enabled.
* **Hyperparameters:** `epochs=20`, `imgsz=640`, `batch=16` (89 batches/epoch), `optimizer=auto` (resolved to `AdamW`, `lr=0.000714`, `momentum=0.9`, `weight_decay=0.0005`), `patience=15`, `seed=42`.
* **Augmentations:** HSV jitter (`h=0.015`, `s=0.7`, `v=0.4`), translation (`0.1`), scale (`0.5`), random erasing (`0.4`), Mosaic (`1.0`, disabled at epoch 10 via `close_mosaic=10`), Albumentations (`Blur`, `MedianBlur`, `ToGray`, `CLAHE` at `p=0.01`), and **`fliplr=0.0`** (horizontal flipping disabled to preserve directional sign semantics such as `no_left_turn` vs. `no_right_turn`).
* **Artifacts Saved:** `/content/runs/detect/ph_road_signs_yolov8s/weights/best.pt` (22.5 MB).

---

## 4. Training Progression (20 Epochs)

Training completed cleanly in **0.169 hours (~10.1 minutes)** with smooth loss convergence and no overfitting divergence between training and validation metrics. Disabling mosaic augmentation after epoch 10 (`close_mosaic=10`) produced a notable validation precision jump (0.894 → 0.935) and steady `mAP@0.5:0.95` gains through epoch 19.

| Epoch | `box_loss` | `cls_loss` | `dfl_loss` | Val Precision | Val Recall | Val mAP@0.5 | Val mAP@0.5:0.95 | Notes |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 1.0230 | 4.9300 | 0.9152 | 0.496 | 0.547 | 0.413 | 0.302 | Initial warm-up |
| 2 | 0.9138 | 1.6300 | 0.8861 | 0.656 | 0.658 | 0.690 | 0.538 | Rapid classification drop |
| 5 | 0.8633 | 0.8344 | 0.8809 | 0.882 | 0.742 | 0.876 | 0.692 | Strong early convergence |
| 6 | 0.8416 | 0.7720 | 0.8703 | 0.782 | 0.786 | 0.817 | 0.644 | Temporary val dip |
| 7 | 0.8292 | 0.7248 | 0.8615 | 0.870 | 0.855 | 0.917 | 0.730 | Surpassed 90% mAP@0.5 |
| 10 | 0.7607 | 0.5768 | 0.8529 | 0.894 | 0.897 | 0.942 | 0.756 | Last mosaic epoch |
| 11 | 0.7263 | 0.5146 | 0.8600 | 0.935 | 0.873 | 0.944 | 0.772 | Post-mosaic precision jump |
| 15 | 0.6793 | 0.4343 | 0.8428 | 0.908 | 0.906 | 0.950 | 0.780 | Steady localization gains |
| 19 | 0.6162 | 0.3723 | 0.8245 | 0.930 | 0.931 | 0.967 | **0.809** | Peak val mAP@0.5:0.95 |
| 20 | **0.5984** | **0.3620** | **0.8117** | **0.952** | 0.924 | **0.967** | 0.808 | Losses still decreasing |

---

## 5. Evaluation Results (`best.pt`)

### Overall Validation vs. Held-Out Test Performance

| Split | Images | Instances | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Validation | 404 | 463 | 0.934 | 0.925 | 0.967 | 0.807 |
| **Test (Held-Out)** | **202** | **222** | **0.9012** | **0.9389** | **0.9704** | **0.7974** |

* **Close Generalization:** Test mAP@0.5 (97.04%) closely matches validation mAP@0.5 (96.7%), indicating no severe overfitting.
* **Real-Time Speed (Test Split, Tesla T4):** Preprocess `2.09 ms` + Inference `10.15 ms` + Postprocess `1.86 ms` = **`14.10 ms/image` (~70.9 FPS)** — more than 2× faster than standard 30 FPS dashcam streams.

### Per-Class Held-Out Test Metrics

| Class | Images | Instances | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **all (overall)** | **202** | **222** | **0.9012** | **0.9389** | **0.9704** | **0.7974** |
| `50kph_speed_limit` | 23 | 23 | 0.9711 | 1.0000 | 1.0000 | 0.8435 |
| `60kph_speed_limit` | 33 | 33 | 0.8337 | 0.9117 | 0.9785 | 0.8020 |
| `80kph_speed_limit` | 19 | 20 | 0.8521 | 1.0000 | 0.9705 | 0.7792 |
| `bike_lane` | 37 | 37 | 0.8789 | 1.0000 | 0.9970 | 0.8401 |
| `no_left_turn` | 13 | 14 | 0.9405 | 0.9286 | 0.9578 | 0.7463 |
| `no_parking` | 25 | 26 | 0.8494 | 0.8682 | 0.9094 | 0.7766 |
| `no_right_turn` | 22 | 22 | 1.0000 | 0.7515 | 0.9560 | 0.7581 |
| `no_uturn` | 19 | 19 | 0.8982 | 0.9293 | 0.9731 | 0.8223 |
| `pedestrian_crossing` | 16 | 16 | 0.9497 | 1.0000 | 1.0000 | 0.8601 |
| `pwd_crossing` | 12 | 12 | 0.8383 | 1.0000 | 0.9619 | 0.7455 |

* **Top Performers:** Five classes achieved **1.0000 Recall** (`50kph_speed_limit`, `80kph_speed_limit`, `bike_lane`, `pedestrian_crossing`, `pwd_crossing`), and both `50kph_speed_limit` and `pedestrian_crossing` achieved **1.0000 mAP@0.5**.
* **Directional Integrity:** Disabling horizontal flip (`fliplr=0.0`) kept `no_left_turn` (93% diagonal accuracy, 7% confusion with `no_right_turn`) and `no_right_turn` (only 5% confusion with `no_left_turn`) well separated.

---

## 6. Driver Warning Prototype Verification

The trained `best.pt` weights were integrated into `DriverWarningSystem` (`conf_threshold=0.50`, `cooldown_sec=4.0`) and tested on 4 held-out scenes:
* **Visual & Audio Alerts Verified:**
  * Sample 1: `no_right_turn` (conf 0.92) → *"Warning: No right turn."*
  * Sample 2: `pwd_crossing` (conf 0.89) → *"Caution: P W D crossing ahead. Slow down."*
  * Sample 3: Co-occurring `pedestrian_crossing` (conf 0.93) & `no_right_turn` (conf 0.76) → chained multi-sign voice warning.
  * Sample 4: `no_parking` → *"Notice: No parking zone."*
* **Cooldown Suppression Verified (`cooldown = 4.0s`):** Triggered 1 alert at `t=0.0s`, suppressed duplicate alert at `t=1.0s` (0 alerts), and re-triggered at `t=5.0s` after cooldown expiration.

---

## 7. Challenges & Error Analysis

1. **Intra-Family Class Confusion:**
   * `no_right_turn` had the lowest recall (**0.7515**, despite 1.0000 precision), with confusion toward visually similar red-circle prohibition signs: `no_parking` (9%), `no_left_turn` (5%), and `50kph_speed_limit` (5%).
   * `no_parking` had the lowest overall mAP@0.5 (**0.9094**, P=0.8494, R=0.8682).
   * `60kph_speed_limit` and `80kph_speed_limit` showed mutual digit confusion (9% of `60kph` predicted as `80kph`; 5% vice versa) at small pixel scales.
2. **Background False Positives:** Every class incurred background false positives—highest on `60kph_speed_limit` (0.19), `80kph_speed_limit` (0.12), `no_parking` (0.12), and `bike_lane` (0.10)—because all dataset splits contain **0 background-only (hard-negative) images**.
3. **Under-Converged Training Horizon:** All training losses (`box_loss`, `cls_loss`, `dfl_loss`) were still declining smoothly at epoch 20 without validation overfitting, leaving headroom to tighten bounding-box regression (`mAP@0.5:0.95` = 0.7974 vs. `mAP@0.5` = 0.9704).
4. **Domain Gap & Class Coverage:** The dataset consists primarily of daytime static Google Street View imagery across 10 classes; nighttime low light, tropical rain, motion blur, windshield glare, and additional DPWH priority signs (*Stop*, *Give Way*, *No Entry*, *Sharp Curve*) are not yet evaluated.
5. **Minor Prototype Constraints:** Colab demo uses online `gTTS` (requires internet), minor OpenCV label clipping occurs near the right frame edge, and 70.9 FPS was benchmarked on a cloud Tesla T4 rather than an embedded edge device.

---

## 8. Next Steps

1. **Extend Training Horizon:** Train for **40–50 epochs** with cosine learning-rate scheduling (`cos_lr=True`) to improve `mAP@0.5:0.95` and fine-grained discrimination (`no_right_turn`, `no_parking`, `60kph` vs. `80kph`).
2. **Reduce Background False Positives:** Add **10–15% hard-negative background-only** Philippine street images (billboards, storefronts, clutter) to the training set.
3. **Temporal Filtering & Confidence Calibration:** Pair a slightly lower confidence threshold (F1 peaks at **0.92 at conf `0.289`**) with **2–3 consecutive frame persistence** in `DriverWarningSystem` to recover missed `no_right_turn` detections while suppressing transient single-frame false alarms.
4. **Real Dashcam & Edge Evaluation:** Evaluate `process_video()` on recorded Philippine dashcam clips across varied lighting/weather, clamp OpenCV label coordinates inside frame bounds, switch to offline TTS (`pyttsx3` or pre-cached audio), and benchmark ONNX/TensorRT (or `YOLOv8n`) for edge deployment.
5. **Final Packaging:** Expand dataset coverage where feasible and publish the finalized notebook report to GitHub Pages.
