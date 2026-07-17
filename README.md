# FUTURE_ML_01 — Sales & Demand Forecasting for Businesses

**Intern:** Pratap Dey
**CIN ID:** FIT/JUL26/ML9909
**Track:** Machine Learning — Future Interns

## Task
Build a model to forecast future sales/demand using historical business data, with clear,
business-ready visual output.

## Dataset
> _Add dataset name + source link here once chosen (e.g. Kaggle "Store Sales - Time Series
> Forecasting" or "Walmart Sales Forecasting")._

Place the raw CSV in `data/raw_sales.csv`.

## Project Structure
```
FUTURE_ML_01/
├── data/
│   └── raw_sales.csv          # your dataset goes here
├── notebooks/
│   └── sales_forecasting.ipynb
├── outputs/
│   └── forecast_plot.png      # generated after running the notebook
└── README.md
```

## Approach
1. **Data Cleaning & Feature Engineering** — handle missing values, parse dates, extract
   day/week/month/year, create lag and rolling-average features.
2. **Modeling** — baseline regression model, compared against a time-series approach.
3. **Evaluation** — RMSE, MAE, and a predicted-vs-actual plot.
4. **Business Insight** — summary of what the forecast means in plain language.

## Skills Gained
Time-series analysis, forecasting, business interpretation.

## Results
## Results
Two models were trained and compared on a time-based train/test split:

| Model | MAE | RMSE |
|---|---|---|
| Linear Regression | 1758.59 | 2394.43 |
| Random Forest | 1749.99 | 2459.69 |

Random Forest was selected as the primary model (slightly lower MAE). The forecast
captures the overall baseline sales trend well, but tends to smooth over sharp,
single-day spikes (up to ~14,000 in actual sales) that occur during high-demand
periods. This means the model is well-suited for regular inventory/demand planning,
with manual buffer stock recommended during known peak periods (e.g. Oct-Dec).

## How to Run
```bash
pip install pandas numpy matplotlib scikit-learn statsmodels
jupyter notebook notebooks/sales_forecasting.ipynb
```