# Zindi Air Quality Competition

## Overview

This repository contains a machine learning project developed for a **Zindi regression competition** focused on predicting air quality.

The objective of the competition is to predict the daily concentration of **PM2.5 particulate matter** in the air for different cities around the world. PM2.5 refers to atmospheric particles with a diameter smaller than 2.5 micrometers and is one of the most harmful air pollutants for human health.

The project follows an iterative data science workflow, starting from a simple baseline model and progressively improving performance through feature engineering, regularization, ensemble learning, temporal modeling, and advanced gradient boosting techniques.

## Competition Goal

The main goal is to build a supervised regression model capable of predicting the target variable:

- **target**: PM2.5 concentration

The evaluation metric used in the competition is:

- **RMSE**: Root Mean Squared Error

The objective is to minimize RMSE on the Zindi leaderboard.

## Dataset

The dataset contains temporal, geographical, meteorological, ground-sensor, and satellite-based features.

Main types of information include:

- Place identifiers
- Dates
- Meteorological variables
- Temperature-related features
- Humidity and precipitation variables
- Wind-related variables
- Satellite atmospheric measurements
- PM2.5 target values in the training set

The training set contains more than 30,000 instances and over 80 attributes.

## Methodology

The project was developed through an experimental and incremental approach. Each submission to Zindi was used to evaluate a different modeling strategy and understand how each decision affected public leaderboard performance.

The workflow included:

1. Data cleaning and removal of leakage columns
2. Missing value imputation
3. Encoding of categorical variables
4. Baseline model creation
5. Model complexity tuning
6. Gradient boosting experiments
7. Ensemble learning
8. Neural network exploration
9. Feature engineering using date variables
10. Log transformation of the target
11. Target encoding analysis
12. Time-based validation
13. Stacking and weighted voting
14. Use of XGBoost, LightGBM, and CatBoost
15. Blind learning by removing geographic identifiers
16. Lag feature generation
17. Granger causality filtering

## Experiments

A total of **20 submissions** were made to the Zindi platform.

The experiments started with a simple `RandomForestRegressor` baseline and evolved toward more advanced ensemble models.

Some of the main models tested were:

- Random Forest Regressor
- HistGradientBoostingRegressor
- ExtraTreesRegressor
- MLPRegressor
- StackingRegressor
- VotingRegressor
- XGBoost Regressor
- LightGBM Regressor
- CatBoost Regressor

## Best Result

The best result was obtained in **Experiment 19**, using a combination of:

- Blind Learning
- Lag Features
- XGBoost
- LightGBM
- Voting Regressor

Best public Zindi score:

```text
RMSE = 30.9360
```

This approach improved significantly over the initial baseline:

```text
Initial RMSE: 36.0058
Best RMSE:    30.9360
```

## Key Techniques

### Blind Learning

One of the most important discoveries was that using `Place_ID` caused the model to overfit geographically. By removing this identifier, the model was forced to learn more general relationships between weather, satellite measurements, and pollution levels.

This improved generalization and reduced the public leaderboard RMSE.

### Lag Features

The strongest improvement came from adding lagged variables from previous days. These features helped the model capture the temporal behavior of air pollution, such as pollutant accumulation and meteorological inertia.

Lag features were generated for selected sensor and atmospheric variables using 1-day, 2-day, and 3-day delays.

### Ensemble Learning

Several ensemble strategies were explored, including:

- Simple voting
- Weighted voting
- Stacking
- Grand ensembles
- Boosting-only ensembles

The final successful approach relied on combining strong gradient boosting models while avoiding weaker models that introduced noise.

## Lessons Learned

This project highlights several important lessons in applied machine learning:

- Public leaderboard performance can differ significantly from local validation.
- More complex models do not always generalize better.
- Target encoding can cause severe overfitting if not handled carefully.
- Removing misleading identifiers can improve generalization.
- Temporal feature engineering can be more valuable than simply increasing model complexity.
- Ensembles work best when the combined models are both strong and complementary.

## Technologies Used

- Python
- pandas
- NumPy
- scikit-learn
- XGBoost
- LightGBM
- CatBoost
- statsmodels
- matplotlib

## Possible Repository Structure

```text
.
├── data/
│   └── README.md
├── notebooks/
│   └── experiments.ipynb
├── src/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── train_model.py
│   └── submission.py
├── submissions/
│   ├── submission_01.csv
│   ├── submission_02.csv
│   └── ...
├── reports/
│   └── P3-Bolanos-Martinez-Pablo.pdf
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/zindi-air-quality-competition.git
```

2. Move into the project folder:

```bash
cd zindi-air-quality-competition
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Run the training or experiment scripts:

```bash
python src/train_model.py
```

5. Generate a submission file:

```bash
python src/submission.py
```

## Author

Pablo Bolaños Martínez

Business Intelligence  
University of Granada  
Academic year 2025-2026

## License

This project is intended for academic and educational purposes.
