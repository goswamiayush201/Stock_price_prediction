# Stock_price_prediction
Stock Price Prediction

This project downloads historical stock data using yfinance and builds baseline regression models to predict the Close price from other OHLCV features. The workflow includes exploratory data analysis (EDA) to visualize price trends and distributions, followed by train-test splitting and modeling with Linear Regression, Lasso, and Ridge. Model performance is evaluated using MSE, RMSE, and R² to assess predictive accuracy and feature regularization effects.

Key steps:

Data ingestion with yfinance (2008-01-01 to 2025-01-18)

EDA: line plots and distributions for Open/Close

Feature/target split (X: OHLCV except Close; y: Close)

Models: LinearRegression, Lasso, Ridge

Metrics: MSE, RMSE, R²
