# Task 3: Customer Churn Prediction

A supervised classification project that predicts whether a telecom customer will leave the service. It compares a class-weighted Random Forest with an XGBoost model using class weighting.

## Objective

Predict the `Churn` label (`Yes` or `No`) from customer account, service, and billing information. The project focuses on ROC-AUC and on how well each model identifies customers who churn.

## Dataset

The IBM Telco Customer Churn dataset contains **7,043 customer records** and **21 columns**. `TotalCharges` is converted from text to numeric values. The 11 blank charge values correspond to customers with zero months of tenure, so they are filled with zero. `customerID` is excluded from model training because it is an identifier.

Source: [IBM Telco Customer Churn CSV](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

## Workflow

1. Inspect the dataset, convert `TotalCharges` to numeric, and handle its 11 blank values.
2. Separate the target from the predictors and split the data into 80% training and 20% test sets, stratifying by churn so both sets keep the same class balance.
3. Impute numeric and categorical values and one-hot encode categorical features in a preprocessing pipeline.
4. Address class imbalance with `class_weight="balanced"` for Random Forest and `scale_pos_weight` for XGBoost.
5. Compare both models with five-fold stratified cross-validation using ROC-AUC, then evaluate the fitted models on the held-out test set.
6. Plot ROC curves, confusion matrices, and the top 10 XGBoost feature importances.

All preprocessing is inside each model pipeline, so it is fitted on the training folds during cross-validation and does not learn from the test set.

## Cross-validation results

| Model | Mean ROC-AUC | Standard deviation |
|---|---:|---:|
| Random Forest | 0.822 | 0.010 |
| XGBoost | 0.844 | 0.010 |

## Held-out test results

| Model | ROC-AUC | Accuracy | Churn precision | Churn recall | Churn F1 |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.823 | 0.771 | 0.560 | 0.636 | 0.596 |
| XGBoost | 0.841 | 0.757 | 0.529 | 0.770 | 0.627 |

XGBoost achieved the higher ROC-AUC and churn recall, so it identified a larger share of customers who actually churned. Random Forest had higher accuracy and churn precision, meaning fewer of its churn alerts were false positives. The more useful model depends on whether the priority is catching more at-risk customers or limiting false alerts. These test metrics use the models' default classification threshold.

## Feature importance

The XGBoost feature-importance chart ranks `Contract_Month-to-month` as the strongest feature in this fitted model. Feature importance describes how the model used features to make predictions; it does not show that a feature causes churn.

## Run the notebook

Follow the environment setup in the [repository README](../../README.md), including the XGBoost dependency. Open [`customer_churn.ipynb`](customer_churn.ipynb) with the `.venv` kernel selected and run all cells from top to bottom. An internet connection is needed to download the dataset.
