# Bayesian Fraud Detection with Uncertainty Quantification

Bayesian credit card fraud detection using probabilistic logistic regression and variational inference.

This project focuses on uncertainty estimation, time-based evaluation, and performance under extreme class imbalance.

## Key Points

- Rare event classification (<0.2% fraud rate)
- Time-based train/test split to prevent leakage
- Precision–Recall AUC as primary metric
- Frequentist logistic regression baseline
- Bayesian logistic regression with posterior predictive uncertainty
- Variational inference (ADVI) used for scalable Bayesian inference

## Results

| Model | ROC AUC | PR AUC |
|------|--------:|-------:|
| Frequentist Logistic Regression | 0.9857 | 0.7531 |
| Bayesian Logistic Regression (ADVI) | 0.9756 | 0.7593 |

The Bayesian model provides competitive performance and calibrated uncertainty estimates.

## Why Bayesian

The Bayesian model outputs a full posterior distribution for fraud risk.  
This enables uncertainty-aware decisions such as automated approval, manual review, or escalation.

## Repository Structure
bayesian-fraud-detection/
├── data/
│ └── creditcard.csv
├── notebooks/
│ └── bayesian_fraud_detection.ipynb
├── src/
├── requirements.txt
└── README.md


## Reproducibility

- Public dataset
- Deterministic notebook
- Runs end to end on a standard machine

See the notebook for full methodology, diagnostics, and analysis.

