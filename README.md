# CM2604 – Telco Customer Churn Prediction

## Project Overview

This project is developed as part of the **CM2604 Machine Learning** module coursework for the 2026/2027 academic year.

The project focuses on developing machine learning classification models to predict customer churn in the telecommunications industry. Customer churn refers to a situation where a customer discontinues their subscription or service with a telecommunications provider.

By analysing customer information and service-related attributes, this project aims to identify patterns associated with customer churn and develop predictive models that can help telecommunications companies understand and anticipate customer cancellations.

## Project Objectives

The main objectives of this project are:

- Perform Exploratory Data Analysis (EDA) to understand the dataset and identify meaningful patterns and relationships.
- Prepare and preprocess the dataset for machine learning.
- Develop and implement three classification algorithms:
  - K-Nearest Neighbours (KNN)
  - Logistic Regression
  - Random Forest
- Perform hyperparameter tuning to improve model performance.
- Evaluate and compare the developed models using appropriate classification evaluation metrics.
- Discuss AI ethics considerations and strategies for maintaining models after deployment.

## Dataset

The project uses the **Telco Customer Churn Dataset**, which contains customer-related information such as:

- Customer demographics and service subscriptions
- Contract types
- Tenure
- Monthly charges
- Total charges
- Customer churn status

**Dataset source:** [Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The target variable is `Churn`, which indicates whether a customer has discontinued the service.

## Technologies and Tools

The following technologies and libraries are intended to be used:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

## Machine Learning Models

The following classification algorithms will be implemented and evaluated:

1. K-Nearest Neighbours (KNN)
2. Logistic Regression
3. Random Forest Classifier

Hyperparameter tuning will be conducted to identify suitable model configurations and compare their performance.

## Model Evaluation

The models will be evaluated using appropriate classification metrics, including:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

The evaluation results will be used to compare the models and identify the most suitable approach for predicting customer churn.

## Repository Structure

The repository will be organized as follows:

```text
CM2604-Telco-Customer-Churn/
│
├── README.md
├── notebooks/
│   └── CM2604_Telco_Customer_Churn.ipynb
│
├── src/
│   ├── preprocessing.py
│   └── models.py
│
├── requirements.txt
└── .gitignore
```

*The repository structure will be updated as the implementation progresses.*

## Project Status

**Currently in progress.**

The project will be updated throughout the development process, including dataset exploration, preprocessing, model implementation, hyperparameter tuning, and evaluation.

## Academic Information

- **Module:** CM2604 – Machine Learning
- **Academic Year:** 2026/2027
- **Assessment:** Individual Assignment with Viva
