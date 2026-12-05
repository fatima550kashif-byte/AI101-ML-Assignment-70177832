# AI-101 Machine Learning Assignment (`AI101-ML-Assignment-70177832`)

**Student Name:** Fatima Kashif  
**Student ID:** 70177832  
**Program:** BS Robotics and Artificial Intelligence, University of Lahore  
**Course:** Introduction to Artificial Intelligence (AI-101)  
**Reproducibility Seed:** `SEED = 42`

---
## Tasks Overview

### 1. Task A2 — Concrete Compressive Strength Prediction (`A2_Concrete_Strength/`)
A tabular regression task predicting concrete compressive strength (in MPa) from ingredient proportions and curing age (1,030 samples). Models were evaluated using 5-fold cross-validation across 8 raw features and 10 domain-engineered features (`w_c_ratio` and `log_age`), with **MLPRegressor** achieving the best test RMSE (`5.3143 MPa`, $R^2 = 0.8904$) and **Random Forest** achieving the lowest test MAE (`3.6990 MPa`).

### 2. Task B2 — Wine Quality Rating Prediction (`B2_Wine_Reviews/`)
A multimodal regression task combining unstructured text reviews (`description`), bottle `price`, and categorical wine metadata (`country`, `province`, `variety`, `winery`, `taster_name`) from 119,988 deduplicated Kaggle wine reviews to predict critic scores (`points` on an 80–100 scale) using leak-free preprocessing pipelines.

### 3. Task C2 — Abstractive News Summarization (`C2_Abstract_Summarisation/`)
An abstractive NLP summarization task on the BBC XSum dataset (19,997 train / 1,000 validation / 1,000 test articles) comparing an extractive **Lead-1** baseline, a custom **Seq2Seq LSTM with Attention**, and a fine-tuned **`t5-small`** Transformer. Fine-tuned `t5-small` achieved the highest test ROUGE F1 scores (`31.02 / 9.60 / 24.15`), followed by a qualitative audit analyzing factual hallucinations.

## Repository Structure

```text
AI101-ML-Assignment-70177832/
├── A2_Concrete_Strength/
│   ├── data/
│   │   └── README.md
│   ├── figures/
│   ├── report/
│   │   ├── source/
│   │   └── A2_Report.pdf
│   └── A2_Concrete_Strength.ipynb
├── B2_Wine_Reviews/
│   ├── data/
│   │   └── README.md
│   ├── figures/
│   ├── report/
│   │   ├── source/
│   │   └── B2_Report.pdf
│   └── B2_Wine_Reviews.ipynb
├── C2_Abstract_Summarisation/
│   ├── data/
│   │   └── README.md
│   ├── figures/
│   ├── report/
│   │   ├── source/
│   │   └── C2_Report.pdf
│   └── C2_Abstract_Summarisation.ipynb
├── AI_DISCLOSURE.md
├── .gitignore
├── README.md
└── requirements.txt
