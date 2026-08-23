# Fraud Detection Pipeline using Supervised Learning

## Overview

This project is part of the **DecodeLabs Industrial Training Program (Project 2)**. The objective is to build a complete supervised machine learning pipeline by cleaning transactional data, performing exploratory data analysis (EDA), handling categorical features, applying SMOTE, and comparing classification models.

## Project Objectives

* Merge 33 Excel sheets into one dataset
* Perform Exploratory Data Analysis (EDA)
* Handle missing values and duplicate records
* Encode categorical features
* Apply SMOTE for class balancing
* Train Logistic Regression and Random Forest models
* Evaluate models using Precision, Recall and F1-score

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Imbalanced-learn (SMOTE)
* Jupyter Notebook

## Project Structure

```text
decode project 2/
│
├── data/
│   └── Dataset for Data Analytics - Google Sheets (1).xlsx
│
├── notebook/
│   └── fraud_detection.ipynb
│
├── outputs/
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   └── classification_report.txt
│
├── requirements.txt
└── README.md
```

## Workflow

1. Data Collection
2. Merge 33 Excel Sheets
3. Exploratory Data Analysis
4. Data Cleaning
5. Feature Engineering
6. Label Encoding
7. Train-Test Split
8. SMOTE
9. Logistic Regression
10. Random Forest
11. Model Evaluation

## Model Performance

| Model               | Accuracy | Precision | Recall | F1 Score |
| ------------------- | -------- | --------- | ------ | -------- |
| Logistic Regression | 20%      | 0.14      | 0.20   | 0.16     |
| Random Forest       | 10%      | 0.07      | 0.10   | 0.08     |

## Conclusion

Logistic Regression performed better than Random Forest on the available dataset. The low performance is mainly due to the small number of labeled training samples, indicating that additional labeled data would improve the predictive capability of the models.
