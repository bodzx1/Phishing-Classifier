# Phishing Website Detection — ML Model Comparison

A comparison of three machine learning models for detecting phishing websites using URL and domain-based features.

## Overview

Phishing detection is framed as a binary classification task. The priority metric is **recall** (minimising false negatives), since a missed phishing site is more dangerous than a false alarm on a legitimate one.

| Label | Meaning |
|-------|---------|
| 1 | Phishing |
| 0 | Legitimate |

## Dataset

- ~11,000 samples, 30 features
- Features encoded as `{-1, 0, 1}` in the raw CSV (suspicious / unknown / legitimate)
- Slightly imbalanced: ~56% legitimate, ~44% phishing
- Stratified splits used throughout to preserve class ratio

## Models

| Model | Split |
|-------|-------|
| Gradient Boosting | 80/20 train/test |
| XGBoost | 80/20 train/test |
| MLP (256→128→64, ReLU) | 60/20/20 train/val/test |

The MLP uses a manual epoch loop with `warm_start=True` to track the training loss curve per epoch.

## Evaluation Metrics

- Accuracy, Precision, Recall (Sensitivity), Specificity
- False Negative Rate (FNR)
- F1 Score
- ROC-AUC
> Fill in values from the notebook outputs after running.

**XGBoost** achieves the best recall and F1, making it the recommended model for deployment despite a slightly lower precision (more false alarms on legitimate sites).

## Visualisations

- Confusion matrices for all three models
- ROC curve overlay with AUC scores
- Bar chart comparing all metrics side by side

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

## Usage

1. Place `dataset.csv` in the same directory as the notebook
2. Run `ML_models.ipynb` top to bottom
3. Results and plots are rendered inline

## File Structure

```
.
├── ML_models.ipynb        # Main notebook
├── dataset.csv            # Raw dataset
└── README.md
```
