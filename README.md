# Forest Fire Recovery Prediction

How long does vegetation take to recover after a wildfire, and what slows it down? This project combines satellite, terrain, soil and climate data for 600 fires in six European countries and models their recovery with machine learning and survival analysis.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Data-Google%20Earth%20Engine-4285F4)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nisanursahin60/forest-fire-recovery-prediction/blob/main/Forest_Fire_Recovery_Prototype_v3.ipynb)

## Key findings

- **Survival analysis ranks fires by recovery speed with a C-index of about 0.70** (0.5 is random, 1.0 is perfect). It uses all 600 fires, including the 165 that did not recover during monitoring.
- **The loss of greenness is the strongest predictor.** An increase of one standard deviation in seasonal NDVI loss goes with a recovery rate about 37% lower.
- **Severe burns recover less often.** 47.5% of the most severely burned third had not recovered by the end of monitoring, compared with 13.5% of the least severely burned third.
- **Predicting the exact month is hard.** The best regression model has a mean absolute error of 10.9 months, only 10.7% better than always predicting the median.

## Data

The sample contains 100 randomly selected fires of at least 1 km² from each of Portugal, Spain, Italy, Greece, Croatia and Romania (2000-2024).

| Source | Used for |
|---|---|
| FIRED | Fire boundaries, dates, size and duration |
| MODIS MOD13Q1 | NDVI time series and burn severity |
| MODIS MCD12Q1 | Land cover |
| SRTM | Elevation, slope and aspect |
| OpenLandMap | Soil properties |
| ERA5-Land | Climate |

## Method

```mermaid
flowchart LR
    A[600 fires] --> B[Monthly NDVI]
    B --> C[Recovery time]
    A --> D[Terrain, severity, soil, climate]
    C --> E[Regression]
    D --> E
    C --> F[Survival analysis]
    D --> F
```

**Definition of recovery:** each month's NDVI is compared with the pre-fire level for the same calendar month. A fire counts as recovered when the 3-month moving average of this difference stays at or above zero for 6 months in a row. Fires are monitored for up to 5 years.

**Two approaches:**

1. **Regression** predicts the recovery time in months, using only the 435 fires that recovered.
2. **Survival analysis** also uses the fires that had not recovered, as censored observations.

## Results

### Survival analysis

600 fires, 10-fold cross-validation repeated 3 times:

| Model | C-index |
|---|---|
| **Coxnet (elastic net)** | **0.696 ± 0.037** |
| Random Survival Forest | 0.693 ± 0.036 |
| Gradient Boosting Survival | 0.692 ± 0.041 |
| XGBoost Cox | 0.690 ± 0.043 |
| Extra Survival Trees | 0.688 ± 0.042 |
| Cox (ridge) | 0.685 ± 0.040 |

The differences between models are smaller than the variation between folds. Coxnet is preferred because it is also the easiest to interpret: it uses 16 of 57 encoded features.

### Testing on unseen countries

Coxnet was trained on five countries and tested on the sixth:

| Test country | C-index |
|---|---|
| Greece | 0.739 |
| Croatia | 0.720 |
| Portugal | 0.694 |
| Spain | 0.664 |
| Italy | 0.635 |
| Romania | 0.511 |

The model does not work for Romania. About 91% of the Romanian fires in the sample are on cropland, where NDVI probably follows planting and harvest rather than natural recovery.

### Regression

435 recovered fires, 10-fold cross-validation:

| Model | MAE (months) | R² |
|---|---|---|
| **LightGBM** | **10.88** | 0.079 |
| LightGBM + CatBoost | 10.99 | 0.060 |
| CatBoost | 11.16 | 0.028 |
| Random Forest | 11.20 | 0.098 |
| Gradient Boosting | 11.22 | 0.083 |
| MLP | 11.24 | 0.080 |
| Ridge | 11.29 | 0.083 |
| KNN | 11.32 | 0.025 |
| SVR | 11.63 | -0.063 |
| Baseline (median) | 12.18 | -0.116 |

## Running the notebook

The notebook runs in Google Colab, and its text and comments are in Turkish. The data files are not included in this repository, so you need:

1. A Google Earth Engine account and project. Replace `forest-recovery-ann` in `ee.Initialize()` with your own project ID.
2. The FIRED event files (`.gpkg`) for the six countries in your Google Drive.
3. Your own Drive folder path in `dosya_klasoru` and `KLASOR`.

All results and charts are saved in the notebook, so you can also read it on GitHub without running it.

## Limitations

- NDVI measures greenness, not the return of the original forest or species.
- Despite the project name, the sample includes many cropland fires. A separate analysis of 279 fires on natural vegetation gave a similar C-index (0.69).
- Burn severity is measured in the first 60 days after a fire, which can overlap with the earliest recoveries.
- Some model settings and features were chosen using the same cross-validation results, so the scores may be slightly optimistic.

## Project status

This is a prototype from an ongoing group project.
