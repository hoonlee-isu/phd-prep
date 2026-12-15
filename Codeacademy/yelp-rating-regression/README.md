# Predicting Yelp Ratings with Linear Regression

This project uses linear regression to find which business features explain a Yelp star rating. It merges six Yelp datasets (188,593 businesses) and compares models trained on different feature sets.

## Results

| Feature set | Features | Test R² |
|---|---|---|
| Review length + age (baseline) | 2 | 0.08 |
| Binary attributes (Wi-Fi, alcohol, …) | 6 | 0.01 |
| Review sentiment only | 1 | 0.61 |
| Numeric features | 19 | 0.67 |
| All features | 25 | **0.68** |

- Review sentiment carries most of the predictive signal.
- Business attributes add little linear predictive power.
- Predictions are compressed toward the mean, and the residual spread differs across rating levels (heteroscedastic).

## Files

- `yelp_regression_Hoon.ipynb`: the full analysis (loading, merging, cleaning, EDA, modeling, prediction)

## Data

The data comes from the Codecademy *Yelp Rating Regression Predictor* project and is not included here because of its size. To run the notebook, put the `yelp_*.json` files in this folder.

## Tools

Python, pandas, scikit-learn, matplotlib
