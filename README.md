# CBS-Technical-Assessment---Forecasting-Macroeconnomic-Analysis
Technical assessment


# Macroeconomic Analysis — Q1

Short notebook pipeline for loading the provided macroeconomic dataset, performing cleaning, simple EDA, training a RandomForest, and running ARIMA forecasts.

**Requirements**
- Python 3.8+ (a venv is recommended)
- Install packages:

```
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels openpyxl
```

**Files**
- Notebook: `Q1/Q1.ipynb` — main analysis and visualization cells.
- Input (attached): `TechnicalAssessment_DataScientist(on contract)_Dateset_Excercise 01_Forecasting_and_MacroeconomicSectorAnalysis.xlsx` (sheet `Data_Monthly`).

**Generated outputs (saved in `Q1/`)**
- `auto_processed.csv` / `processed_macro.csv` — processed and imputed data
- `auto_missing_heatmap.png`, `run_missing_heatmap.png` — missing-value heatmaps
- `auto_corr_heatmap.png`, `run_corr_heatmap.png` — correlation heatmaps
- `tuned_rf_importances.png`, `run_rf_importances.png` — RandomForest importances
- `arima_tuned_forecast.png`, `run_arima_forecast.png` — ARIMA forecast plots
- `rf_search_results.json`, `best_arima_params.txt`, `run_forecast.txt` — tuning outputs and forecasts

**Quick run**
1. From the `Q1` directory, create/activate a Python environment.
2. Install requirements (see above).
3. Open and run the notebook `Q1/Q1.ipynb` top-to-bottom.

**Notes**
- The notebook auto-detects the attached Excel file and uses `Data_Monthly` when present.
- If the workbook/sheet is not found, the notebook falls back to synthetic sample data.
- Correlation, RandomForest and ARIMA steps will be skipped if insufficient numeric data is present.

**Reproduce tuning**
- RandomForest hyperparameter search and ARIMA grid-search are executed by cells added to the notebook; results are written to `rf_search_results.json` and `best_arima_params.txt`.

**Git**
- Updated notebook and outputs have been committed locally.

If you want the README modified (add usage examples, explain specific cells, or change package versions), tell me what to include.

