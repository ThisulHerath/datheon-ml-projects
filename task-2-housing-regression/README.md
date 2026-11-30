# Task 2: California Housing Value Prediction

A supervised regression project that predicts census block-group median house values and compares Ordinary Least Squares (OLS), Ridge, and Lasso models.

## Objective

Predict `median_house_value` from location, housing, household, and income features. The target is a continuous dollar value, so this is a **regression** task.

## Dataset

The California Housing CSV contains **20,640 rows** and **10 original columns**. It includes 207 missing values in `total_bedrooms` and one categorical feature, `ocean_proximity`.

Source: [California Housing dataset CSV](https://raw.githubusercontent.com/ageron/handson-ml2/master/datasets/housing/housing.csv)

## Feature engineering

The notebook creates:

- `rooms_per_household`
- `bedrooms_per_room`
- `population_per_household`
- `income_x_rooms_per_household` (an income-by-rooms interaction)

## Workflow

1. Inspect the data, missing values, categories, and numeric correlations.
2. Split into 80% training and 20% test data, stratifying by binned `median_income`.
3. Impute numeric values with training-set medians and scale them; impute and one-hot encode categorical features.
4. Train an OLS baseline and tune Ridge and Lasso regularization strengths with three-fold cross-validation.
5. Compare RMSE, MAE, and R² on the held-out test set.
6. Plot actual versus predicted values and residual distributions.

Preprocessing is kept in each model pipeline, so imputers, scalers, and encoders are fitted using training folds only during cross-validation.

## Test-set results

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| OLS | $66,850.99 | $49,034.45 | 0.66 |
| Ridge | $66,958.09 | $49,011.59 | 0.66 |
| Lasso | $66,948.79 | $49,026.43 | 0.66 |

OLS had the lowest RMSE, while Ridge had the lowest MAE. The differences are small, and all three models achieved the same R² to two decimal places. Ridge and Lasso both selected `alpha = 100` from their respective search grids.

## Interpretation and limitations

The models capture the broad relationship between the features and house values, but the actual-versus-predicted plots still show substantial spread. Residuals have a positive tail, meaning the models underpredict some higher-value districts. The data also has an upper-value cap, visible as a vertical band near $500,000. Ordinary linear models can predict below-zero values, so their outputs are not constrained to physically possible prices.

## Run the notebook

Follow the environment setup in the [repository README](../../README.md), then open [`housing_regression.ipynb`](housing_regression.ipynb) with the `.venv` kernel selected. Run all cells from top to bottom. An internet connection is needed to load the CSV.
