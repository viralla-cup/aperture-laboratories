# DLC Assignment 1 — Leakage-Free Intrusion Detection on CIC-IDS2017

A reproducible, 6-task machine learning pipeline for binary network intrusion detection (`BENIGN` vs. `ATTACK`) on the **CIC-IDS2017** dataset, comparing classical baselines (`LogisticRegression`, `HistGradientBoostingClassifier`) against a PyTorch Multi-Layer Perceptron (`IntrusionMLP`), alongside a controlled data-leakage experiment.

## Repository Structure

```
assignment_1/
├── DLC_A1.ipynb            # Main end-to-end Google Colab notebook (Tasks 1–6)
├── README.md               # Project overview and reproduction instructions
├── requirements.txt        # Pinned Python dependencies
└── split_manifest.csv.gz   # Exact row-ID and hash mapping for Train/Val/Test splits
```

> **Note:** Raw dataset archives (`MachineLearningCSV.zip`) and model checkpoints (`best_mlp.pt`) are excluded from version control due to size.

## Environment & Dependencies

All experiments were executed in **Google Colab (CPU runtime)** to ensure a fair training and inference speed comparison across `scikit-learn` and `PyTorch` models.

To install dependencies locally:

```
pip install -r requirements.txt
```

Key pinned versions: `pandas==2.2.3`, `numpy==2.4.6`, `scikit-learn==1.6.1`, `torch==2.14.1`, `matplotlib==3.10.0`.

## Dataset Setup

1. Download `MachineLearningCSV.zip` and `MachineLearningCSV.md5` from the official [CIC-IDS2017 dataset page](https://www.unb.ca/cic/datasets/ids-2017.html).
2. Upload both files to your Google Drive at:
   ```
   /MyDrive/DLC_A1/MachineLearningCSV.zip
   /MyDrive/DLC_A1/MachineLearningCSV.md5
   ```
   *(If running locally, update `DRIVE_DIR` in Cell 1 of `DLC_A1.ipynb`.)*

## Reproducing the Results

1. Open `DLC_A1.ipynb` in Google Colab.
2. Select **Runtime → Restart session and run all** (`Ctrl+F9`) to execute all 21 cells sequentially from a clean state.
3. Reproducibility is enforced via:
   * Fixed global seed (`SEED = 42`) for data splitting and classical baselines.
   * 3-seed evaluation (`42, 123, 2026`) for the PyTorch MLP.
   * MD5 checksum verification of the raw archive in Cell 1 (`4f83860afbf29cac8163854095bf6cf7`, `Match: True`).
   * Saved `split_manifest.csv.gz` guaranteeing `0 / 0 / 0` feature-vector overlap across splits.

## Pipeline Summary (Tasks 1–6)

1. **Task 1 — Raw Data Audit:** Loaded all 8 CSV files (2,830,743 rows, 78 features, 1.21 GB in `float32`). Identified 331,200 exact duplicates (11.70%), 7,144 conflicting-label rows (719 unique feature vectors), `NaN`/`Inf` values in `Flow Bytes/s` and `Flow Packets/s`, 8 constant features, 7 identical non-constant feature pairs, negative CICFlowMeter artifacts across 13 columns, and 3 broken Web Attack label encodings.
2. **Task 2 — Cleaning & Leakage-Free Splits:** Normalized labels, dropped 7 duplicate columns and `Destination Port` prior to deduplication, added negative-window indicator flags, clipped negative values to `0`, removed 83,116 conflicting and 548,467 exact duplicate rows (retaining 2,199,160 unique flows), and performed a stratified `70 / 15 / 15` split (`0 / 0 / 0` hash overlap). All stateful preprocessing (`SimpleImputer`, `VarianceThreshold`, `log1p`, `StandardScaler`) was fitted strictly on `train`.
3. **Task 3 — Classical Baselines:** Tuned `LogisticRegression` (`C = 10.0`) and `HistGradientBoostingClassifier` (`learning_rate = 0.1`, `max_leaf_nodes = 63`) on a 200k stratified subsample by validation PR-AUC, then retrained on the full 1,539,412 training rows.
4. **Task 4 — PyTorch MLP:** Trained `IntrusionMLP` (`64 → 128 → 64 → 1`, ReLU, Dropout `0.2`, 16,641 parameters) with weighted `BCEWithLogitsLoss` (`pos_weight = 5.5416`), Adam (`lr = 1e-3`, `weight_decay = 1e-4`), and early stopping on validation PR-AUC across 3 seeds (`0.999606 ± 0.000016`, mean train time `286.39s ± 20.41s`).
5. **Task 5 — Evaluation & Error Analysis:** Selected decision thresholds on `val` (Max F1) and evaluated once on the held-out `test` set. Analyzed confusion matrix, per-attack recall (highlighting low recall on stealthy/rare classes like `Bot`, `Infiltration`, and `SQL Injection`), and 12 misclassified flows.
6. **Task 6 — Leakage Experiment:** Contrasted the clean pipeline against a naive leaky pipeline (no deduplication, `Destination Port` retained, imputer/scaler fitted on all 2.83M rows), revealing **59,200 test rows (13.94%)** with exact feature-vector copies in `train`.

## Key Test Results (Clean Pipeline)

| Model | Test PR-AUC | Test ROC-AUC | Test F1 | FPR | False Alarms / 1M | Train Time (s) | Inference (ms / 10k) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 0.976765 | 0.995753 | 0.93548 | 0.012918 | 12,918 | 129.43 | **2.91** |
| **HistGradientBoosting** | 0.999049 | **0.999960** | **0.99764** | **0.000318** | **318** | 138.58 | 257.80 |
| **PyTorch MLP (Seed 123)** | **0.999590** | 0.999909 | 0.99366 | 0.000719 | 719 | 304.56 | 7.50 |