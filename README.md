# CM2604 – Telco Customer Churn Prediction

Individual coursework for CM2604 Machine Learning (2026/2027). The project predicts whether a telecom customer will churn using KNN, Logistic Regression and Random Forest.

## Dataset
[Telco Customer Churn (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7,043 customers, 21 attributes, 26.5% churn.

## Method
- Cleaning: TotalCharges converted to numeric (11 blanks set to 0, all zero-tenure customers), customerID removed, Churn encoded 1/0.
- Feature engineering: NumServices, TenureGroup, AvgChargePerMonth (AvgChargePerMonth excluded from models: correlation 0.996 with MonthlyCharges).
- Stratified 80:20 train/test split (random_state = 42); median imputation, scaling and one-hot encoding inside a Pipeline.
- Setting A: default parameters. Setting B: GridSearchCV, 5-fold stratified cross-validation, F1 scoring.

## Results (test set, 1,409 customers)
| Setting | Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| A: Baseline | KNN | 0.752 | 0.534 | 0.521 | 0.528 | 0.777 |
| A: Baseline | Logistic Regression | 0.798 | 0.651 | 0.519 | 0.577 | 0.842 |
| A: Baseline | Random Forest | 0.775 | 0.599 | 0.463 | 0.522 | 0.818 |
| B: Tuned | KNN | 0.781 | 0.594 | 0.559 | 0.576 | 0.826 |
| B: Tuned | Logistic Regression | 0.742 | 0.509 | 0.783 | 0.617 | 0.840 |
| B: Tuned | Random Forest | 0.776 | 0.565 | 0.676 | 0.616 | 0.838 |

Selected model: Logistic Regression (highest tuned F1 and recall). Permutation importance and a fairness check (senior citizens and gender) are included.

## Repository structure
- `data/` – original dataset, `telco_clean.csv`, `telco_features.csv`
- `notebooks/churn_analysis.ipynb` – full analysis
- `results/` – charts and metric tables
- `reports/` – final report (PDF)

## How to run
Open `notebooks/churn_analysis.ipynb` in Google Colab and choose Runtime, then Run all. The notebook asks for Google Drive access because it saves results to a Drive folder named "CM2604 Machine Learning Coursework" (Results and Dataset subfolders). Tuning takes about 5–8 minutes.

## Module
CM2604 Machine Learning – Individual Assignment with Viva
