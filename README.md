# Metabolic Syndrome Risk Classifier

A machine learning project to predict the risk of **Metabolic Syndrome** using kNN and Naive Bayes classifiers, built as part of the **Introduction to Data Science** course at **German International University (GIU)**, Spring 2026.

The project was submitted as a Kaggle competition, achieving **86.7% accuracy** and **0.95 ROC-AUC** across 56 hyperparameter configurations.

## Objective

Predict whether a patient is at risk of Metabolic Syndrome (`1 = At Risk`, `0 = No Risk`) using clinical observation data with missing values, varying scales, and categorical features.

## Dataset

**Metabolic Syndrome Risk Dataset** — Kaggle Competition (messy clinical data with missing values)

Features include clinical measurements such as BMI, blood pressure, glucose levels, waist circumference, and triglycerides.

## Project Steps

### Step 1 — Data Preparation
- Loaded `train.csv` and `test.csv`
- Missing value analysis
- Feature engineering (6 new medical ratio features)
- Train/validation split (80/20, stratified)
- Preprocessing pipeline: median imputation + StandardScaler for numerical, OneHotEncoder for categorical

### Step 2 — Hyperparameter Tuning
- **kNN:** Tested multiple values of `k` and distance metrics (Euclidean vs Manhattan) — 56 configurations total
- **Naive Bayes:** Tuned `var_smoothing` across multiple values

### Step 3 — Model Evaluation
Both models evaluated on the validation set using:
- Confusion Matrix
- Accuracy, Recall, Precision, Specificity, F1-Score
- ROC-AUC curve

### Step 4 — Kaggle Submission
- Best model retrained on full training data
- Predictions generated for `test.csv` and submitted to Kaggle leaderboard

## Results

| Metric | kNN | Naive Bayes |
|--------|-----|-------------|
| Accuracy | 86.7% | — |
| ROC-AUC | 0.95 | — |

kNN was selected as the final model based on superior ROC-AUC performance.

## Technologies

- Python 3
- Pandas, NumPy
- Scikit-learn (kNN, GaussianNB, StandardScaler, OneHotEncoder, Pipeline)
- Matplotlib, Seaborn
- Kaggle Competition

## Author

**Ahmed Saadallah** — 16008325

**Course:** Introduction to Data Science — GIU, Spring 2026
