# Financial Data Science Notebooks

This repository contains two independent notebook projects exploring financial data with statistical modeling and machine learning.

## Projects

### NIFTY 50 volatility forecasting
Forecasting conditional volatility in NIFTY 50 daily returns with a GARCH(1,1) model. The analysis covers price and return exploration, stationarity and ARCH-effect tests, model diagnostics, and annualized volatility forecasts.

[Open `main.ipynb`](main.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/subhamrungta-debug/volatility-model-nifty/blob/main/main.ipynb)

### Company bankruptcy prediction
An end-to-end classification workflow using financial ratios, including exploratory analysis, preprocessing, class-imbalance handling, model comparison, evaluation, and interpretable predictions. The notebook describes synthetic data generated from the published dataset schema; it should not be read as analysis of the original company-level observations.

[Open `4_corporate_bankruptcy_prediction.ipynb`](4_corporate_bankruptcy_prediction.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/subhamrungta-debug/volatility-model-nifty/blob/main/4_corporate_bankruptcy_prediction.ipynb)

## NIFTY 50 volatility analysis

The GARCH notebook downloads historical NIFTY 50 closing prices with `yfinance`, calculates daily log returns, and examines their statistical properties. It tests stationarity using the Augmented Dickey-Fuller test and checks for ARCH effects before fitting a Student's t GARCH(1,1) model.

The notebook includes model summaries, standardized-residual and conditional-volatility diagnostics, and a 30-day conditional variance forecast expressed as annualized volatility. Forecasts are illustrative statistical estimates, not investment advice or guarantees of future market behavior.
