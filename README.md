# Machine Learning & Data Science Projects

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=24&duration=3200&pause=900&color=4C78A8&center=true&vCenter=true&width=760&lines=Practical+machine+learning+with+Python;Classification,+regression,+and+NLP;Iris,+housing,+churn,+and+review+sentiment" alt="Animated headline: Python projects in classification, regression, NLP, and review sentiment" />
  <br />
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white" alt="Python 3.14" />
  <img src="https://img.shields.io/badge/Scikit--learn-Machine_Learning-F7931E?logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebooks" />
</div>

A growing collection of practical, notebook-based machine-learning projects. Each project includes its own problem description, data preparation, model evaluation, visualizations, and findings.

## Projects

### Task 1 — Iris Flower Classification

Predict Iris species from sepal and petal measurements. Compare Logistic Regression with a Decision Tree using classification metrics, confusion matrices, a pairplot, and two-feature decision-boundary visualizations.

[Task 1 overview and results](task-1-iris-classification/README.md) · [Open notebook](task-1-iris-classification/iris_classification.ipynb)

### Task 2 — California Housing Value Prediction

Predict census block-group median house values. Engineer household-level features, prepare numeric and categorical data, and compare OLS, Ridge, and Lasso regression.

[Task 2 overview and results](task-2-housing-regression/README.md) · [Open notebook](task-2-housing-regression/housing_regression.ipynb)

### Task 3 — Customer Churn Prediction

Predict telecom customer churn and compare class-weighted Random Forest and XGBoost models. Evaluate ROC-AUC, churn precision and recall, confusion matrices, and feature importance.

[Task 3 overview and results](task-3-customer-churn/README.md) · [Open notebook](task-3-customer-churn/customer_churn.ipynb)

### Task 4 — Review Sentiment Classification

Clean product and movie review text, transform it with TF-IDF, compare Multinomial Naive Bayes and Logistic Regression, and try custom reviews with a prediction helper.

[Task 4 overview and results](task-4-sentiment-analysis/README.md) · [Open notebook](task-4-sentiment-analysis/sentiment_analysis.ipynb)

## Getting started

Requirements: Python 3.10 or newer, VS Code with the Python and Jupyter extensions, and an internet connection for downloading the datasets.

From this repository folder, create a virtual environment and install the libraries used by the notebooks:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install pandas scikit-learn seaborn matplotlib xgboost nltk jupyter
```

Open the notebook you want to run, select the `.venv` kernel, and execute its cells from top to bottom. The `.venv` folder is local to your machine and should not be uploaded to GitHub.

## Repository structure

```text
datheon-ml-projects/
├── README.md
├── task-1-iris-classification/
│   ├── README.md
│   └── iris_classification.ipynb
├── task-2-housing-regression/
│   ├── README.md
│   └── housing_regression.ipynb
├── task-3-customer-churn/
│   ├── README.md
│   └── customer_churn.ipynb
└── task-4-sentiment-analysis/
    ├── README.md
    ├── data/
    │   ├── sentiment_reviews.csv
    │   └── uci_sentiment_reviews.csv
    └── sentiment_analysis.ipynb
```

## Notes

The animated headline is served by the external [readme-typing-svg](https://readme-typing-svg.demolab.com/) service. The project descriptions and links remain available if that service is unavailable.
