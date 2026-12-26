# KQC7015_FSA1
KQC7015 Course FSA Source Code

## Machine failure prediction in manufacturing

This project reproduces the AI4I experiments for KQC7015 FSA 1. Download [FSA1_Source.zip](./FSA1_Source.zip) and extract it. Run the commands below in the folder containing main.py. The archive preserves the src, data, reference and verification directories. Python 3.14.2 (64-bit) and scikit-learn 1.8.0 were tested on Windows. No GPU, cloud credentials, notebook, external data service or Office installation is needed to run the experiment.

## Run in PowerShell

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
.\.venv\Scripts\python.exe verify.py
```

On other platforms use an equivalent Python 3.14 environment. Install dependencies with pip before running main.py and verify.py.

## What the program does

1. src/train.py verifies the original file hash, exports quality checks, produces the 80/20 stratified holdout, then fits the baselines and runs 20 × 5 forest fits plus the refit. Seed 42 and the same shuffled stratified folds apply throughout. The model uses Type and the five numeric measurements only. Identifiers and subtype flags cannot enter the ColumnTransformer.
2. src/evaluate.py selects soft voting by pooled development F1 and the tuned forest cutoff by minimum FP + 10 FN. It saves decision.json before evaluation. It also refits the fixed forest on rows 1–8000 for an order sensitivity check. This secondary split overlaps the original development set and is not independent temporal validation.
3. src/plots.py writes nine PNG files to figures/. Results go to results/. Running main.py again in the same destination replaces its generated files. Use --output for a different directory.
4. verify.py compares the new data against reference/results in the archive. In the full working folder it accepts two result paths, as above. Runtime, environment metadata and the redundant aggregate timing table are excluded. Floating-point tolerance is 1e-10 relative and 1e-12 absolute. The verification also reports SHA-256 equality on splits, out-of-fold scores and test predictions.

## Reading outputs

- split.csv uses UDI as key. Fold 0 denotes test rows, folds 1–5 denote training validation folds. oof.csv contains the 8,000 out-of-fold rows. predictions.csv contains the 2,000 test rows. Columns ending in _pred are hard decisions.
- LR, DT and KNN are individual models. RF is the default forest. Tuned uses the chosen settings at 0.5. Selected uses the same scores at the training-selected cutoff. H and S mean hard and soft voting. Digits encode weights in LR, DT, KNN order. H111 is majority voting. H322, H131 and H113 are checks on decision equivalence.
- test.csv reports TP, FP, FN, TN, F1, AP, ROC AUC, relative costs C5/C10/C20 and timings. A score equal to the cutoff triggers inspection. Cost ratios are scenarios, not factory accounting data. The test metrics in the report use the first run. The reproduction comparison is in verification/comparison.txt.
- cv_results.csv records the 20 candidate settings. fold_metrics.csv and cv_summary.csv report validation statistics. voting_cv.csv and thresholds_cv.csv are the development sweeps. groups.csv and order_check.csv give additional checks.

## Data attribution

AI4I 2020 Predictive Maintenance Dataset (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C . Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The included data/ai4i2020.csv is unmodified. SHA-256 is dc6630cd9b1f0f853922fad78a1b6436570d3f1ec863f1dd5c4340ac56bc8a8e. The industrial setting is simulated. These labels indicate current failure, with no future horizon.

OpenAI ChatGPT assisted with the code, experimental workflow, interpretation and written materials. The scripts run the actual experiments locally.

