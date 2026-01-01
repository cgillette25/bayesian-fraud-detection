# Bayesian Anomaly Detection on Credit Card Fraud (PyMC + MCMC)

This project demonstrates Bayesian statistical modeling for anomaly detection on an extremely imbalanced dataset using PyMC and Markov Chain Monte Carlo (NUTS). It emphasizes posterior inference, uncertainty quantification, posterior predictive checks, and decision-making under class imbalance.

## Dataset
Credit Card Fraud Detection (Kaggle): anonymized PCA features (V1–V28) plus `Time`, `Amount`, and target `Class`.

## Method Overview
- Frequentist baseline: logistic regression (scikit-learn)
- Bayesian model: logistic regression with weakly informative priors + hierarchical shrinkage
- Inference: MCMC (NUTS), convergence diagnostics (R-hat, ESS), trace plots
- Model criticism: posterior predictive checks
- Evaluation: ROC AUC and PR AUC (primary), threshold selection under cost asymmetry
- Split strategy: **time-based split** (train on earlier transactions; test on later transactions)

## Reproducibility
Create a Python virtual environment
Install dependencies from requirements.txt
Download the Kaggle dataset into the local data directory
Run notebooks/01_bayesian_fraud_detection.ipynb

## Structure
notebooks/ — analysis and results
src/ — data, models, metrics, plots
outputs/ — generated figures and report artifacts