# Sea Turtle Weight Prediction

## Project Overview

This project focuses on predicting the weight of green sea turtles using biometric features.

The goal is to build, compare and evaluate regression models that can estimate turtle weight based on physical measurements such as shell size, head size, flipper size, age-related features and shell condition.

## Dataset

The dataset contains biometric information about sea turtles.

Main feature groups:

- shell measurements
- head measurements
- flipper measurements
- age-related features
- shell condition features
- turtle weight as the target variable

The dataset is stored in:

```text
data/turtles.csv
```

## Goal

Build a regression model to predict the weight of green sea turtles.

## Workflow

The project includes:

- data loading and initial inspection
- data cleaning and preprocessing
- filtering data for green sea turtles
- missing value analysis
- duplicate handling
- outlier analysis
- exploratory data analysis
- correlation analysis using PhiK
- multicollinearity check
- train / validation / test split
- training several regression models
- model comparison using regression metrics
- final model evaluation on the test set
- feature importance analysis
- simple prediction function for manual input

## Models

The following models were tested:

- Linear Regression
- Ridge Regression
- Lasso Regression
- SGDRegressor
- DummyRegressor

## Results

The best model was Ridge Regression.

Final test metrics:

| Metric | Value |
|---|---:|
| MAE | ~3.85 kg |
| MSE | ~26.40 |
| R² | ~0.978 |
| MAPE | ~4.14% |

## Tech Stack

- Python
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn
- PhiK
- Jupyter Notebook

## Project Structure

```text
sea-turtle-weight-prediction/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── sea_turtle_weight_prediction.ipynb
├── data/
│   ├── turtles.csv
│   └── README.md
└── images/
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/EdyardGem/sea-turtle-weight-prediction.git
```

2. Open the project folder:

```bash
cd sea-turtle-weight-prediction
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open the notebook:

```text
notebooks/sea_turtle_weight_prediction.ipynb
```

## Status

Project prepared for Data Science / Machine Learning portfolio.