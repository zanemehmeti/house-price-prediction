# House Price Prediction

## Overview
This project predicts house prices based on real estate features using Python. 
It demonstrates data cleaning, feature engineering, and a simple Linear Regression model.

## Files
- HousePrediction.ipynb — Jupyter notebook with the full workflow: data cleaning, encoding, scaling, model training, and evaluation.
- Housing.csv — Dataset containing house features and prices.

## Features
- Cleaned and preprocessed housing dataset
- Handled missing values using mean, median, mode, and interpolation
- Encoded categorical variables with Label, One-Hot, Binary, and Ordinal encoding
- Evaluated model performance using MSE and RMSE
- Visualized key features with boxplots

## Notes
- RMSE is large (~$4 million) because house prices are in the millions.
- Linear Regression is used as a basic model, more advanced models (Random Forest, XGBoost) can improve predictions.
