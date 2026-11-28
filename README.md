# Data Science Mini Projects

Five Python notebooks covering exploratory data analysis, statistical simulation, regression, text classification, and recommendation. Each project includes a notebook and a short README with its methods, results, and run instructions.

## Projects

| Project | What the notebook demonstrates | Files |
| --- | --- | --- |
| **Basic Statistical Methods** | Compares simulated samples with theoretical distributions, explores the law of large numbers and the central limit theorem, and uses Monte Carlo random walks to approximate a solution to Laplace’s equation. | [Notebook](Basic%20statistical%20methods/Basic_statistical_methods.ipynb) · [README](Basic%20statistical%20methods/README.md) |
| **Simple Data Exploration** | Uses summary statistics and visualizations to explore 21,613 King County home sales. Filters homes by buyer criteria and ranks the matches by price per square foot. | [Notebook](Data%20Exploration/Simple_Data_Exploration.ipynb) · [README](Data%20Exploration/README.md) |
| **Linear and Polynomial Regression** | Models home prices from living area and other property features. Compares polynomial fits of different degrees and evaluates two predictor sets on the same test split using mean squared error. | [Notebook](Regression/Linear_and_polynomial_regression.ipynb) · [README](Regression/README.md) |
| **Animal Crossing Review Sentiment Classification** | Uses bag-of-words features and logistic regression to classify reviews. Reducing the vocabulary from 12,015 terms to 20 sped up prediction on vectorized reviews and lowered test accuracy from 90.4% to 69.4%. | [Notebook](Classification/Classification_of_Animal_Crosing_Reviews.ipynb) · [README](Classification/README.md) |
| **Joke Recommender System** | Collects ratings for ten jokes, finds users with similar preferences using cosine distance, and recommends a joke using the closest user’s ratings. | [Notebook](Reccomender_system/Recommender_system.ipynb) · [README](Reccomender_system/README.md) |

## How to run

Clone the repository and install the dependencies with Python 3.12.

```bash
git clone https://github.com/jan-szydlowski/Data_Science-Mini_Projects.git
cd Data_Science-Mini_Projects
python -m pip install jupyterlab "numpy>=2" pandas scipy matplotlib seaborn statsmodels scikit-learn
python -m jupyterlab
```

Open a notebook in its project folder and select **Run → Run All Cells**. The statistical simulation notebook generates its own data. The other notebooks read CSV files included in their project folders. The recommender’s final cell asks for ratings interactively.

## License

[MIT License](LICENSE)
