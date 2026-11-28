# Simple Data Exploration

[`Simple_Data_Exploration.ipynb`](Simple_Data_Exploration.ipynb) uses pandas, Matplotlib, and statsmodels to explore 21,613 home sales in King County, Washington. The final exercise filters homes by a buyer’s criteria and ranks the results by sale price per square foot of living space.

## Notebook contents

| Topic | What the notebook demonstrates |
| --- | --- |
| Data inspection and descriptive statistics | Loads a CSV, separates numerical measurements from fields such as identifiers and ratings, and summarizes numerical columns with `describe()`. The mean sale price is about 540,088 USD and the median is 450,000 USD. |
| Sale price and property features | Uses scatter plots to compare sale price with living area, lot size, bathroom count, and construction grade. Uses grouped box plots to compare median prices and price spread across grades. |
| Geographic exploration | Plots sale prices by ZIP code and uses a latitude–longitude scatter plot with transparent markers to reveal areas where sales cluster. |
| Categorical visualization | Uses a mosaic plot to show how frequently different view and condition ratings occur together. |
| Filtering and comparing subsets | Uses Boolean indexing to select 154 sales of homes with exactly three bedrooms, two bathrooms, and two floors. Highlights the selected sales on the full price-versus-grade scatter plot. |
| Price per square foot | Divides sale price by living area and sorts the filtered sales in ascending order. The lowest price per square foot in the subset is about 95.94 USD. |

## How to run

The notebook was saved using Python 3.12 and uses pandas, NumPy, Matplotlib, and statsmodels. Place `kc_house_data.csv` in the same folder as the notebook, then run the following commands from that folder.

```bash
python -m pip install jupyterlab pandas numpy matplotlib statsmodels
python -m jupyterlab Simple_Data_Exploration.ipynb
```

In JupyterLab, select **Run → Run All Cells** to execute the notebook from top to bottom. In Google Colab, upload `kc_house_data.csv` to the session before running the cells.

The notebook’s saved plots and tables can be viewed without the CSV.
