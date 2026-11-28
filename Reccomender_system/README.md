# Joke Recommender System

[`Recommender_system.ipynb`](Recommender_system.ipynb) builds an interactive joke recommender using the Jester dataset. It uses user-based collaborative filtering to recommend a joke based on ratings from users with similar preferences.

## Notebook contents

| Topic | What the notebook demonstrates |
| --- | --- |
| Preparing the ratings data | Loads joke texts and ratings from separate CSV files. Transposes the ratings matrix so each row represents a user and each column represents a joke. |
| Collecting user preferences | Presents 10 randomly selected jokes and accepts ratings from −10 to 10. Stores the answers in a ratings vector aligned with the dataset. |
| Finding similar users | Uses scikit-learn’s `NearestNeighbors` with cosine distance to compare the new ratings vector with existing users. |
| Generating a recommendation | Ranks jokes with a zero in the new user’s profile by the closest neighbor’s ratings and recommends the top result. Because missing ratings are stored as zeros, an explicit rating of 0 is also treated as unrated. |

## How to run

Download `JokeText.csv` and `UserRatings1.csv` from the [Jester Collaborative Filtering dataset on Kaggle](https://www.kaggle.com/datasets/aakaashjois/jester-collaborative-filtering-dataset). Place both files in the same folder as the notebook. Keep the original row order in both files because the notebook matches jokes by row position.

Run these commands from the notebook folder.

```bash
python -m pip install jupyterlab numpy pandas scikit-learn matplotlib seaborn
python -m jupyterlab Recommender_system.ipynb
```

In JupyterLab, select **Run → Run All Cells**. The final cell prompts you for 10 ratings and then displays one recommended joke. In Google Colab, upload both CSV files to the session before running the cells. The jokes shown can vary between runs.
