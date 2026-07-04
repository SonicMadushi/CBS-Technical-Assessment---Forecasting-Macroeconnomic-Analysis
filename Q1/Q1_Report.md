# Q1 Forecasting Report

## Summary Metrics

- Total periods: 60
- Mean inflation: 5.157
- Median inflation: 5.156
- Inflation std dev: 1.089
- Inflation range: 2.447 to 7.270

## Stationarity Results (ADF)

- Inflation: stat=-6.167, p=0.000, stationary=True
- AWPR: stat=-7.871, p=0.000, stationary=True
- AWLR: stat=-7.710, p=0.000, stationary=True
- T_Bill_Yield: stat=-7.482, p=0.000, stationary=True
- M1: stat=-0.039, p=0.955, stationary=False
- M2: stat=-0.062, p=0.953, stationary=False
- M2b: stat=-0.059, p=0.953, stationary=False
- Credit: stat=-0.460, p=0.900, stationary=False
- Exchange_Rate: stat=-2.784, p=0.061, stationary=False

## Forecast Model Performance

- RMSE: 0.7853
- MAE: 0.5140

## Feature Importances

- AWPR: 0.2002
- T_Bill_Yield: 0.1594
- AWLR: 0.1585
- M2b: 0.1122
- Exchange_Rate: 0.1075
- Credit: 0.1004
- M1: 0.0854
- M2: 0.0764

## Generated Visuals

- Q1_inflation_trend.png
- Q1_correlation_matrix.png
- Q1_feature_importance.png
- Q1_forecast_evaluation.png
