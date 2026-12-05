# Lithology Classification from Well Logs (FORCE 2020)

Predicting 12 lithology classes from wireline logs of 108 wells (about 1.3 million samples).

## Workflow
- Data cleaning, exploratory analysis and feature engineering
- PCA linear dimension: broken stick (1), Kaiser (4), condition number ≤ 10 (8)
- One-attribute classifiers
- Comparison of four models with 5-fold cross-validation grouped by well

## Results (Random Forest)
| Metric | Cross-validation | 10 test wells |
|---|---|---| 
| Macro-F1 | 0.477 | 0.434 |
| Balanced accuracy | 0.497 | 0.486 |
| Accuracy | 0.708 | 0.730 |

Shale and Sandstone are predicted well; Chalk, Dolomite and Marl remain unreliable.

## How to run
Open the notebook in Google Colab and run all cells. The data loads directly from the source.

## Data
[FORCE 2020 on PetroDB](https://petrodb.ocortez.com/force_2020/),
[Zenodo record](https://doi.org/10.5281/zenodo.4351156), CC BY 4.0.
