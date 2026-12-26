# Yes Bank Stock Closing Price Prediction

Historical stock time-series analysis exploring how closing prices evolve over time.

## Objective
Compare statistical forecasting methods using historical closing-price observations.

## Workflow
- Inspect and clean OHLC data; examine trends and distributions.
- Analyze historical price behavior and correlations.
- Reserve the final 10 observations for testing.
- Fit and compare ARIMA and SARIMA models, including parameter exploration.
- Assess forecast error with MAE and RMSE and visualize predicted versus actual closing prices.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Statsmodels and Scikit-learn.

## Notebook
[Open the original project notebook](YesBank_Stock_Prediction.ipynb).

To reproduce, provide the original historical dataset, update the Colab data path, install the dependencies and run the notebook in order.

## Limitations
Historical test performance is not evidence of future investment returns. A stronger evaluation would use rolling-origin backtesting, a naive baseline and independent parameter selection. Stock prices are affected by unpredictable market conditions.

## Contributions
Team project; Mukesh Regar and the other contributors are credited in the notebook.
