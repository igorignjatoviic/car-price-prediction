# Car Price Prediction – Machine Learning

A machine learning project focused on predicting the market price of used cars using **Multiple Linear Regression** and other regression algorithms.

The goal is to analyze how vehicle characteristics influence selling prices and build models capable of estimating car prices based on available data.

## Dataset

The project uses the [Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho) from Kaggle, containing approximately 4,300 vehicle records.

The dataset includes the following features:

- Car name
- Year of manufacture
- Selling price (target variable)
- Kilometers driven
- Fuel type
- Transmission type
- Seller type
- Number of previous owners

## Methodology

The project follows several stages:

1. **Exploratory Data Analysis (EDA)** – Analyzing feature distributions, correlations, and outliers.
2. **Data Preprocessing** – Handling missing values, normalizing numerical features, and encoding categorical variables using One-Hot Encoding.
3. **Regression Analysis** – Examining the suitability of linear regression for the problem.
4. **Model Implementation** – Building and training regression models.
5. **Model Comparison** – Comparing different algorithms:
   - Linear Regression
   - Ridge Regression
   - Lasso Regression
   - Random Forest Regression
6. **Feature Analysis** – Examining feature importance and interpreting model coefficients.

## Evaluation Metrics

The models are evaluated using:

- **R² Score** – Measures how well the model explains the variance in car prices.
- **MSE (Mean Squared Error)** – Measures the average squared prediction error.
- **RMSE (Root Mean Squared Error)** – Measures prediction error in the same units as the target variable.

The dataset is divided into training, validation, and test sets using a 60/20/20 split.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Objective

The main objective is to develop and compare regression models, identify the most suitable approach for used car price prediction, and understand the influence of individual vehicle characteristics on market prices.
