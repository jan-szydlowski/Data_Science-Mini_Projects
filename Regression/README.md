# Linear and Polynomial Regression

[`Linear_and_polynomial_regression.ipynb`](Linear_and_polynomial_regression.ipynb) uses scikit-learn to model home sale prices in King County. It starts with living area as a single predictor, then explores how polynomial degree and predictor choice affect model error.

## Notebook contents

| Topic | What the notebook demonstrates |
| --- | --- |
| Simple linear regression | Fits a line to predict sale price from living area using the first 1,000 sales. Plots the fit alongside the observations and reports an in-sample R² of 0.497. |
| Polynomial features | Uses `PolynomialFeatures` and `LinearRegression` to fit and plot curves of degrees 1 through 8. Compares their training mean squared errors (MSE). |
| Training and test error | Uses a reproducible 70/30 split to compare MSE on training and held-out data. When run from top to bottom, the plot labels are offset because the loop splits the previous iteration’s features before creating the current ones. The labels 1–8 correspond to actual degrees 8, 1, 2, 3, 4, 5, 6, and 7. |
| Reversing predictor and target | Fits a separate linear model that uses sale price to predict living area, showing how the regression changes when the prediction target changes. |
| Comparing predictor sets | Fits two degree-3 models using living area, grade, and view on the same 50/50 split. Replacing lot area with property condition reduces test MSE from 54.05 billion to 47.96 billion squared dollars on that split. |

## How to run

The notebook was saved using Python 3.9 and uses pandas, NumPy, Matplotlib, and scikit-learn. Place `kc_house_data.csv` in the same folder as the notebook, then run the following commands from that folder.

```bash
python -m pip install jupyterlab pandas numpy matplotlib scikit-learn
python -m jupyterlab Linear_and_polynomial_regression.ipynb
```

In JupyterLab, select **Run → Run All Cells**. In Google Colab, upload `kc_house_data.csv` to the session before running the cells. The saved plots and results can also be viewed directly in the notebook.
