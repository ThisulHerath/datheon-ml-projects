# Task 1: Iris Flower Classification

This notebook builds and compares two supervised machine-learning classifiers that predict an Iris flower's species from its measurements.

## Objective

Predict **setosa**, **versicolor**, or **virginica** from sepal length, sepal width, petal length, and petal width.

## Dataset

The dataset contains 150 flowers: 50 samples per species. The notebook loads the CSV from the [Seaborn data repository](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv).

## Method

- Explore the features with a Seaborn pairplot.
- Use a stratified 80/20 train/test split (`random_state=42`).
- Train Logistic Regression using StandardScaler fitted on training data only.
- Train a Decision Tree using the original measurements.
- Compare accuracy, weighted precision, weighted recall, weighted F1-score, and per-species metrics.
- Plot confusion matrices for both classifiers.
- Visualize decision regions using petal length and petal width.

The decision-boundary plots use separate two-feature visualization models. The reported evaluation metrics come from the main classifiers trained on all four measurements.

## Results and interpretation

Run the notebook from top to bottom to generate the metric table and plots. The test set contains 30 flowers, so one prediction changes accuracy by about 3.3 percentage points. The pairplot shows that setosa separates clearly by petal measurements, while versicolor and virginica overlap more.

## Run the notebook

Follow the environment setup in the [repository README](../../README.md), then open [`iris_classification.ipynb`](iris_classification.ipynb) with the `.venv` kernel selected. An internet connection is needed to load the CSV.
