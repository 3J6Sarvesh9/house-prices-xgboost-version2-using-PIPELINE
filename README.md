# House Prices Prediction - Pipeline Version

## Project Overview

This project is my second implementation of the Kaggle House Prices competition.

Unlike my first version, which used manual preprocessing with `fillna()`, `get_dummies()`, and feature alignment, this version uses an industry-style machine learning pipeline built with:

* Pipeline
* ColumnTransformer
* SimpleImputer
* OneHotEncoder
* XGBoost Regressor

The goal is to predict house sale prices based on various property features.

## Dataset

Kaggle Competition:

House Prices - Advanced Regression Techniques

The dataset contains information about residential homes and their sale prices.

## Technologies Used

* Python
* Pandas
* Scikit-Learn
* XGBoost

## Pipeline Architecture

### Numeric Features

* Median Imputation

### Categorical Features

* Most Frequent Imputation
* One-Hot Encoding

### Model

* XGBoost Regressor

  * n_estimators = 800
  * learning_rate = 0.1
  * max_depth = 3
  * random_state = 42

## Custom Domain Handling

Several missing values were replaced with meaningful categories:

* NoGarage
* NoBasement
* NoPool
* NoFence
* NoFireplace
* NoAlleyAccess

This preserves information instead of treating every missing value as unknown.

## Results

### Original Version

* Kaggle Score: 0.13501

### Pipeline Version

* Kaggle Score: 0.13374
* Leaderboard Rank: ~2510

The pipeline version achieved a better score while providing a cleaner and more maintainable workflow.

## Key Learnings

* Building reusable machine learning pipelines
* Using ColumnTransformer for mixed data types
* Automatic preprocessing during training and prediction
* Handling unseen categories with OneHotEncoder
* Avoiding train-test feature mismatch issues
* Industry-standard machine learning workflow

## Future Improvements

* Hyperparameter tuning
* Feature engineering
* Cross-validation optimization
* Ensemble methods

## Author

Sarvesh Zade

Machine Learning Learning Journey Project
