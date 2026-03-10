# Regularization Comparison Notebook

This project compares **Linear Regression**, **Ridge Regression (L2)**, and **Lasso Regression (L1)** on the California Housing dataset using scikit-learn.

Notebook: `Regularization_compare.ipynb`

## What the notebook does

1. Loads the California Housing dataset.
2. Splits data into train/test sets (`test_size=0.2`, `random_state=42`).
3. Standardizes features with `StandardScaler` (important for regularization).
4. Trains:
   - `LinearRegression()`
   - `Ridge(alpha=1.0)`
   - `Lasso(alpha=0.1)`
5. Evaluates models using RMSE.
6. Compares coefficients across models.
7. Visualizes:
   - Signed coefficients
   - Absolute coefficient magnitudes
8. Counts how many coefficients Lasso sets exactly to zero.

## Observed results in the current notebook output

- Linear Regression RMSE: `0.7456`
- Ridge Regression RMSE: `0.7456`
- Lasso Regression RMSE: `0.8244`
- Lasso zeroed coefficients: `5`

These results show that Ridge is very close to plain linear regression here, while Lasso (with `alpha=0.1`) is more sparse and less accurate on this split.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- scikit-learn
- Jupyter Notebook or JupyterLab

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## Run

```bash
jupyter notebook Regularization_compare.ipynb
```

## Video Walkthrough

Watch the full notebook walkthrough here:  
https://youtu.be/j3v2BUgbVAw
