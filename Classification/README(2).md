# Animal Crossing Review Sentiment Classification

[`Classification_of_Animal_Crosing_Reviews.ipynb`](Classification_of_Animal_Crosing_Reviews.ipynb) uses scikit-learn to classify *Animal Crossing: New Horizons* reviews as positive or negative based on their text. It compares two logistic regression models to see how limiting the vocabulary affects test accuracy and prediction time.

## Notebook contents

| Topic | What the notebook demonstrates |
| --- | --- |
| Text preprocessing and sentiment labels | Fills missing values, removes punctuation, and converts review scores into sentiment labels. Scores of 0–4 are negative and 6–10 are positive. Excluding neutral reviews scored 5 leaves 2,921 reviews. |
| Train–test split and bag-of-words features | Splits the reviews into 2,336 training and 585 test examples. Fits `CountVectorizer` on the training text, then uses the same vocabulary to transform the test reviews. |
| Model training and interpretation | Fits logistic regression and maps coefficients back to individual words. For example, “perfect” is associated with positive predictions and “unacceptable” with negative predictions. |
| Reviewing predictions | Uses predicted probabilities to find the five test reviews the model scores most strongly in each sentiment class. |
| Vocabulary size and performance | Compares the full vocabulary of 12,015 terms with a fixed list of 20 words on the same test set. Test accuracy drops from 90.4% to 69.4%. Prediction time on already vectorized reviews drops from 572 µs to 163 µs per benchmark loop, about 3.5 times faster in the recorded run. |

## How to run

The notebook was saved using Python 3.11 and imports pandas, NumPy, Matplotlib, and scikit-learn. Download `user_reviews.csv` from the [Animal Crossing dataset on Kaggle](https://www.kaggle.com/datasets/jessemostipak/animal-crossing?select=user_reviews.csv) and place it in the same folder as the notebook. Run the following commands from that folder.

```bash
python -m pip install jupyterlab pandas numpy matplotlib scikit-learn
python -m jupyterlab Classification_of_Animal_Crosing_Reviews.ipynb
```

In JupyterLab, select **Run → Run All Cells**. In Google Colab, upload `user_reviews.csv` to the session before running the cells. The timing measurements may vary between runs and machines.
