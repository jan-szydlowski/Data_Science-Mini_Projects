# Basic Statistical Methods

[`Basic_statistical_methods.ipynb`](Basic_statistical_methods.ipynb) uses Python simulations to explore probability distributions, sample means, and how sampling methods affect the results. The final exercise uses random walks to approximate a solution to Laplace’s equation.

## Notebook contents

| Topic | What the notebook demonstrates |
| --- | --- |
| Common probability distributions | Draws 1,000 observations each from the normal, exponential, chi-square, and uniform distributions. Compares sample histograms, means, and variances with their theoretical counterparts. |
| Law of large numbers | Shows how sample means and variances behave as the sample size increases from 2 to 1,000. |
| Central limit theorem | Compares histograms of sample means for sample sizes of 1, 4, 9, and 16, using 500 repeated samples for each size and distribution. |
| Acceptance–rejection sampling | Draws 10,000 observations from a target density on `[0, 1]` and compares their histogram with the theoretical density curve. |
| Sampling points in the unit disk | Compares sampling the radius uniformly, rejecting points outside the disk, and setting the radius to `r = sqrt(U)` with `U` drawn uniformly from `[0, 1]`. The last two methods sample uniformly by area. |
| Monte Carlo method for Laplace’s equation | Approximates the solution on a 100 × 100 grid with Dirichlet boundary conditions. Values at interior points are estimated by averaging the boundary values reached by random walks. |

## How to run

The notebook was saved using Python 3.12 and uses NumPy, SciPy, and Matplotlib. Run the following commands in the folder containing the notebook.

```bash
python -m pip install jupyterlab "numpy>=2" scipy matplotlib
python -m jupyterlab Basic_statistical_methods.ipynb
```

In JupyterLab, select **Run → Run All Cells** to execute the notebook from top to bottom. You can also open the notebook in Google Colab and run all cells there.

The notebook generates its own data and requires no external data files. It uses no fixed random seed, so the histograms, sample means, and sample variances can vary between runs.
