# NBA Shot Prediction

Can in-game context predict whether an NBA shot goes in? This project uses the 2014–15 NBA Shot Logs dataset to compare three classification models and find which factors matter most.

*Individual final project for DATS 2103 (Data Mining), The George Washington University, April 2026. Built independently by Lamine Diaby.*

## Results at a glance

| Model | Avg. accuracy (5-fold CV) | AUROC |
|---|---|---|
| **Logistic Regression** | **60.6%** | **0.625** |
| Random Forest | 59.8% | 0.611 |
| K-Nearest Neighbors | 58.2% | 0.583 |
| Baseline (always predict "miss") | 54.4% | 0.500 |

*AUROC is measured on the test set of the fifth fold.*

**Logistic Regression performed best.** This was a surprise, since tree-based models usually beat linear ones. With only 9 predictors and a lot of natural randomness in shot-making, a simpler decision boundary held up better.

## Key findings

Random Forest feature importance shows what drives a make:

| Feature | Importance |
|---|---|
| Shot distance | 0.214 |
| Shot clock remaining | 0.204 |
| Closest defender distance | 0.179 |
| Touch time | 0.151 |
| Shot number | 0.119 |
| Home game | 0.026 |
| 3-pointer | 0.007 |

Shots closer to the rim, with more time on the shot clock and more space from the defender, go in more often. Whether a shot is a 2 or a 3, and whether it's a home game, barely matter: **shot quality matters more than shot type.**

## Data

- **Source:** [NBA Shot Logs on Kaggle](https://www.kaggle.com/datasets/dansbecker/nba-shot-logs), 128,069 shots, 21 columns
- **Cleaning:**
  - Dropped 5,567 rows with no shot clock (about 4.3%; there's no shot clock when the game clock is shorter than it)
  - Encoded home/away and 2-/3-pointer as binary features
  - Removed identifiers (game ID, matchup, player ID)
  - Removed `FGM` to avoid data leakage, since it directly encodes the outcome
  - Removed player name so the model learns shot context instead of memorizing the best players
- **Final dataset:** 122,502 shots, 9 predictors, standardized with `StandardScaler`

**Predictors:** home game, shot number, period, shot clock, dribbles, touch time, shot distance, 3-pointer, closest defender distance

## Method

- Models: Logistic Regression, Random Forest, K-Nearest Neighbors (scikit-learn)
- Evaluation: 80/20 train/test split, 5-fold cross-validation, accuracy and AUROC

## Limitations

- No player skill variables
- No shot type (layup vs. jump shot) or team defensive scheme
- The data is from 2014–15; the game, especially the 3-point shot, has changed a lot since

## Repository contents

| File | Description |
|---|---|
| `nba_shot_prediction.ipynb` | Full analysis: cleaning, modeling, evaluation, ROC curves |
| `NBA_Shot_Prediction_Report.pdf` | Written report as submitted for class. Its KNN accuracy (57.6%) predates a fix in the notebook, where KNN now predicts on scaled test data (58.2%). |

## How to run

1. Download `shot_logs.csv` from the Kaggle link above and put it in this folder
2. Install the packages: `pip install pandas scikit-learn matplotlib jupyter`
3. Open the notebook: `jupyter notebook nba_shot_prediction.ipynb`

## Tools

Python · pandas · scikit-learn · Jupyter
