# NYC Yellow Taxi Trip Analysis — Assignment 2
**Machine Learning: Tip Amount Prediction**

This repository contains the Assignment 2 submission for the Data Engineering & Machine Learning pipeline course. The notebook predicts taxi tip amounts using the NYC Yellow Taxi Trip dataset (January 2024).

## Overview

The notebook is fully self-contained — it downloads the raw data automatically, applies the cleaning pipeline, engineers features, trains multiple models, and evaluates results. No local dataset or prior setup is required.

## Requirements

- Python 3.10+
- See `requirements.txt` for all packages

## Setup

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Open the notebook:
```bash
jupyter notebook assignment2.ipynb
```

4. Run all cells:
- **Kernel → Restart & Run All**
- The notebook will automatically download the raw data (~50MB) on first run
- Subsequent runs will skip the download if the file already exists locally

## What the Notebook Does

1. **Data Ingestion & Cleaning** — Downloads NYC Yellow Taxi Trip Records (January 2024) and taxi zone lookup table, applies cleaning rules (null removal, invalid fare/distance filtering, reversed timestamp removal)
2. **Part 1** — Feature engineering, target variable creation, stratified train/val/test split, scaling
3. **Part 2** — Baseline models (Linear Regression, Random Forest Regressor, Logistic Regression, Random Forest Classifier), hyperparameter tuning, PyTorch neural network
4. **Part 3** — Full test set evaluation, ROC curves, confusion matrix, residual analysis, feature importance, written analysis
5. **Part 4** — Documentation summary

## Notes

- `data/` is excluded from version control via `.gitignore`
- No model files or data files are committed to this repository
- `random_state=42` is used throughout for reproducibility