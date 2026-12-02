# Task A2: Concrete Compressive Strength Prediction

**Student:** Fatima Kashif | **Roll No:** 70177832 | **Section:** A  
**Course:** AI-101 Introduction to Artificial Intelligence (The University of Lahore)  
**Instructor:** Dr. Muhammad Awais, AI Architect  

## Overview
This task builds and evaluates supervised regression models predicting concrete compressive strength (`strength_mpa`, in MPa) from concrete mix components and curing age, comparing 8 raw features against 10 engineered features (`w_c_ratio` and `log_age`).

## Dataset
- **Source:** UCI Machine Learning Repository — Concrete Compressive Strength (`id=165`, I-Cheng Yeh, 1998)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Size & Cleaning:** 1,030 laboratory concrete test rows, 8 numeric input features, 0 missing values (0 rows removed)
- **Split & Reproducibility:** 80/20 train/test split (824 train / 206 test) using fixed `SEED = 42` and 5-fold cross-validation on the training split (`scoring="neg_root_mean_squared_error"`). Data access instructions are in `data/README.md`.

## Key Results (Test Set: 206 Samples)

| Feature Set | Model | 5-Fold CV RMSE | Test MAE (MPa) | Test RMSE (MPa) | Test R2 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 8 Raw | Linear Regression | 10.6271 +- 0.4772 | 7.7456 | 9.7965 | 0.6276 |
| 8 Raw | Poly + Ridge (`d=3, alpha=0.01`) | 6.2187 +- 0.4732 | 4.9731 | 6.8131 | 0.8199 |
| 8 Raw | Random Forest (`n=500, d=20`) | 5.2938 +- 0.3921 | 3.7735 | 5.4991 | 0.8826 |
| 8 Raw | MLPRegressor (`(128, 64), alpha=0.1`) | 5.6990 +- 0.6676 | 4.1730 | 5.7443 | 0.8719 |
| 10 Eng | Linear Regression | 7.0596 +- 0.5275 | 5.2949 | 6.5623 | 0.8329 |
| 10 Eng | Poly + Ridge (`d=3, alpha=0.1`) | 5.0726 +- 0.4883 | 4.1881 | 5.9222 | 0.8639 |
| 10 Eng | Random Forest (`n=200, d=None`) | 5.2846 +- 0.3301 | **3.6990** | 5.3816 | 0.8876 |
| 10 Eng | MLPRegressor (`(128, 64), alpha=0.01`) | 5.1567 +- 0.4321 | 3.7194 | **5.3143** | **0.8904** |

## Folder Contents
- `A2_notebook.ipynb` — Complete reproducible pipeline (EDA, feature engineering, 5-fold CV tuning, test evaluation, error analysis)
- `data/README.md` — Dataset fetch instructions via `ucimlrepo`
- `figures/` — Saved PNG figures (`a2_histograms_all_features.png`, `a2_scatter_age_and_wc.png`, `a2_pred_vs_actual_best.png`, `a2_residuals_pred_and_age.png`, `a2_rf_feature_importance.png`)
- `report/70177832_A2_Report.pdf` — Compiled 2-page IEEE double-column report
- `report/source/main.tex` — Overleaf LaTeX source
