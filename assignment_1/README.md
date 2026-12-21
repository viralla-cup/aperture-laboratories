# Assignment 1: Leakage-Free Data Preparation and MLP-Based Intrusion Detection (CIC-IDS2017)

**Course:** Deep Learning in Cybersecurity (DLC), Astana IT University  
**Author:** Alibi Baltabay (Group CS-2428)  
**Team:** Aperture (`aperture-laboratories`)

## 1. Repository Structure (`assignment_1/`)
- `DLC_A1.ipynb` — Executed Jupyter notebook (`[1]`–`[21]`) containing all six tasks (Data Audit, Cleaning & Leakage-Free Splits, Classical Baselines, PyTorch MLP, Evaluation & Error Analysis, Leakage Experiment).
- `requirements.txt` — Pinned Python package versions used during the clean run.
- `split_manifest.csv.gz` — Deterministic train/validation/test row indices and 64-bit feature-vector hashes (2,199,160 cleaned rows) for exact split reconstruction.
- `README.md` — Reproduction guide, hardware/timing details, and verified summary metrics.

> **Dataset policy:** The raw CIC-IDS2017 archive (`MachineLearningCSV.zip`) is **not** committed to this repository or submitted to Moodle.

## 2. Dataset Setup & Path
1. Download `MachineLearningCSV.zip` and `MachineLearningCSV.md5` from the official CIC-IDS2017 dataset page (`CIC-IDS-2017/CSVs`).
2. Verify archive integrity (expected MD5: `4f83860afbf29cac8163854095bf6cf7`):
   ```bash
   md5sum MachineLearningCSV.zip
   ```
3. Place `MachineLearningCSV.zip` in the data directory expected by Cell 1:
   - **Google Colab (default):** `/content/drive/MyDrive/DLC_A1/MachineLearningCSV.zip`
   - **Local execution:** Place `MachineLearningCSV.zip` in a local folder (e.g., `./data/`), comment out the `drive.mount(...)` lines in Cell 1, and set `DRIVE_DIR = "./data"`.

## 3. Environment & Run Commands
- **Python version:** Python 3.10+ (executed in Google Colab Python 3 runtime)
- **Pinned libraries (`requirements.txt`):** `pandas==2.2.3`, `numpy==2.4.6`, `scikit-learn==1.6.1`, `torch==2.14.1`, `matplotlib==3.10.0`

### Local Execution
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook DLC_A1.ipynb
```
Run all cells sequentially from top to bottom (**Kernel → Restart & Run All**).

### Google Colab Execution
1. Upload `DLC_A1.ipynb` to Colab and place `MachineLearningCSV.zip` in `/content/drive/MyDrive/DLC_A1/`.
2. Select **Runtime → Restart session and run all** (`[1]` through `[21]`).

## 4. Random Seeds, Hardware & Expected Run Time
- **Random seeds:**
  - Data splits, subsampling, and classical baselines: `SEED = 42`
  - PyTorch MLP multi-seed evaluation: `SEEDS = [42, 123, 2026]` (selected best checkpoint: `Seed 123`)
- **Hardware used:** Google Colab CPU-only runtime (standard 2 vCPU x86_64 instance, ~12.7 GB RAM, `torch 2.14.1+cpu`; no GPU used). Minimum local recommendation: 8 GB RAM (16 GB recommended) with `float32` loading.
- **Expected total run time (CPU):** **~28–32 minutes** end-to-end:
  - Data loading, audit, deduplication, hashing, and preprocessing (Cells 1–10): ~2–4 min
  - Logistic Regression tuning + full training (Cell 11): ~3.2 min (`64.8s` tune + `129.43s` full train)
  - HistGradientBoosting tuning + full training (Cell 12): ~5.2 min (`170.5s` tune + `138.58s` full train)
  - PyTorch MLP 3-seed training (Cells 13–16): ~14.3 min (`290.31s` + `304.56s` + `264.30s`)
  - Test evaluation, error analysis, and naive leakage experiment (Cells 17–21): ~4–5 min (`219.76s` naive HistGB train + inference/hashing)

## 5. Leakage-Free Pipeline Summary
1. **Column removal before deduplication:** Dropped 7 redundant identical-pair columns (`Fwd Header Length.1`, `Subflow Fwd/Bwd Packets`, `Avg Fwd/Bwd Segment Size`, `SYN Flag Count`, `CWE Flag Count`) and `Destination Port`.
2. **Cleaning & deduplication before splitting:** Normalized broken web-attack labels, added negative TCP window indicator flags, clipped invalid negative values at 0, dropped all conflicting-label feature vectors (83,116 rows), and removed exact duplicates (548,467 rows) — reducing 2,830,743 raw flows to 2,199,160 unique, conflict-free flows.
3. **Stratified 70/15/15 split (`SEED = 42`):** Train = 1,539,412 | Val = 329,874 | Test = 329,874 (15.29% attack rate), verified at **0 / 0 / 0** row-hash overlap across splits and exported to `split_manifest.csv.gz`.
4. **Stateless vs. stateful preprocessing:**
   - *Stateless (deterministic):* `±inf -> NaN`, window flags, clipping negatives at 0, and `log1p` compression.
   - *Stateful (fitted on Train only via `sklearn.pipeline.Pipeline`):* `SimpleImputer(strategy='median')`, `VarianceThreshold(0.0)` (removes 8 zero-variance columns), and `StandardScaler` -> 64 final input features.

## 6. Verified Test-Set Results (Single Evaluation, CPU)

| Model | Val Thresh. | PR-AUC | ROC-AUC | F1 | Precision | Recall | FPR | Accuracy | FA / 1M Benign (Total*) | Train (s) | Inf (ms / 10k) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.7630 | 0.976765 | 0.995753 | 0.93548 | 0.92935 | 0.94170 | 0.012918 | 0.98014 | 12,918 (~10,944) | 129.43 | 2.91 |
| HistGradientBoosting | 0.8368 | 0.999049 | 0.999960 | 0.99764 | 0.99823 | 0.99705 | 0.000318 | 0.99928 | 318 (~270) | 138.58 | 257.80 |
| PyTorch MLP (Seed 123) | 0.8246 | 0.999590 | 0.999909 | 0.99366 | 0.99600 | 0.99133 | 0.000719 | 0.99807 | 719 (~609) | 304.56 | 7.50 |

*\*`FPR × 1,000,000` reports false alarms per 1M benign flows (an upper bound for real SOC traffic where >99% of flows are benign). Values in parentheses reflect 1M total flows at the cleaned test set's 84.71% benign share.*

- **MLP 3-seed validation stability (16,641 trainable parameters):** Val PR-AUC = `0.999606 ± 0.000016`, mean train time = `286.39s ± 20.41s`, mean inference = `10.06 ms / 10k flows`.
- **Leakage experiment (HistGB):** Naive split on raw rows leaked **59,200 / 424,612 (13.94%)** test feature vectors into train (59,077 full-row copies), shifting Recall from `0.99705` to `0.99891`, FPR from `0.000318` to `0.000865`, and PR-AUC from `0.999049` to `0.994600`.
