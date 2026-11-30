# Iris Flower Classification

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=24&duration=3200&pause=900&color=4C78A8&center=true&vCenter=true&width=760&lines=Explore+Iris+flower+measurements;Compare+Logistic+Regression+and+Decision+Trees;Visualize+three+species+with+Python" alt="Animated headline: Explore Iris measurements, compare models, and visualize species" />
  <br />
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white" alt="Python 3.14" />
  <img src="https://img.shields.io/badge/Scikit--learn-Classification-F7931E?logo=scikitlearn&logoColor=white" alt="Scikit-learn classification" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook" />
</div>

An end-to-end machine-learning notebook that predicts an Iris flower's species from its physical measurements. It compares **Logistic Regression** and a **Decision Tree** and explains their results with evaluation metrics and visualizations.

> Educational portfolio project — the notebook demonstrates a supervised classification workflow using the public Iris dataset.

## Project overview

The goal is to predict one of three species—**setosa**, **versicolor**, or **virginica**—from four numeric measurements:

- Sepal length and width
- Petal length and width

The dataset has **150 samples**, with **50 examples per species**.

## Workflow

1. Load and inspect the Iris CSV using Pandas.
2. Explore feature relationships with a Seaborn pairplot.
3. Create a reproducible, stratified **80/20 train/test split**.
4. Standardize features for Logistic Regression, fitting the scaler on training data only. The Decision Tree uses the original measurements.
5. Train and compare Logistic Regression and Decision Tree classifiers.
6. Report accuracy, weighted precision, weighted recall, weighted F1-score, and per-species classification reports.
7. Visualize the results with confusion-matrix heatmaps and two-feature decision-boundary plots.

The decision-boundary charts use separate visualization models trained on **petal length and petal width** so their predictions can be shown on a 2D plot. The reported evaluation metrics come from the main models trained with all four measurements.

## Results

Run the notebook from top to bottom to generate the metric table, per-species reports, confusion matrices, pairplot, and decision-boundary visualizations. The test set contains 30 flowers, so each individual prediction affects accuracy by about 3.3 percentage points.

## Run locally

Requirements: Python 3.10 or newer and VS Code with the Python and Jupyter extensions, or another Jupyter Notebook environment.

From the repository folder, create and activate a virtual environment, then install the packages:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install pandas scikit-learn seaborn matplotlib jupyter
```

Open `task-1-iris-classification/iris_classification.ipynb`, select the `.venv` Python kernel, and run the cells from top to bottom. The notebook loads the CSV directly from the source link below, so an internet connection is needed for that step.

## Task documentation

- [Task 1: Iris Flower Classification](task-1-iris-classification/README.md)

## Repository structure

```text
datheon-ml-projects/
├── README.md
└── task-1-iris-classification/
    ├── README.md
    └── iris_classification.ipynb
```
## Data source

The notebook reads the Iris dataset from the [Seaborn data repository](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv).

## Notes

- The `.venv` folder is a local environment and should not be committed to GitHub.
- The animated headline is loaded from the external [readme-typing-svg](https://readme-typing-svg.demolab.com/) service; the rest of this README remains readable if that service is unavailable.
