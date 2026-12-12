# Time Series Analysis Projects — TSA'25

**TSA'25 | C&A Club, IIT Guwahati | March 2025 – April 2025**

A collection of two time-series assignments completed as part of TSA'25. The work covers hourly air-quality forecasting and short-horizon stock analysis using historical Indian market data.

## Project Overview

This repository contains two assignments:

| Assignment | Project | Core focus |
|---|---|---|
| Assignment 1 | Air Quality Data Analysis | Forecast hourly pollutant and sensor readings for the next 48 hours |
| Assignment 2 | Data-Driven Stock Analysis using Time Series Models on StockGro | Compare stock forecasting approaches and use forecasts and volatility to inform a virtual portfolio |

---

## Assignment 1 — Air Quality Data Analysis

### Objective

Forecast the next **48 hourly observations** for 13 air-quality and environmental variables using the supplied AirQualityUCI dataset. Model performance is assessed on the final 10% of the time series using Root Mean Squared Error (RMSE).

### Dataset

The assignment brief describes 9,358 hourly observations from an air-quality monitoring system. The dataset contains reference-analyser pollutant concentrations, chemical sensor responses, and weather variables.

Variables modelled in the notebook:

- `CO(GT)` — carbon monoxide
- `PT08.S1(CO)` — sensor response
- `NMHC(GT)` — non-methane hydrocarbons
- `C6H6(GT)` — benzene
- `PT08.S2(NMHC)` — sensor response
- `NOx(GT)` — nitrogen oxides
- `PT08.S3(NOx)` — sensor response
- `NO2(GT)` — nitrogen dioxide
- `PT08.S4(NO2)` — sensor response
- `PT08.S5(O3)` — sensor response
- `T` — temperature
- `RH` — relative humidity
- `AH` — absolute humidity

### Workflow

1. **Data loading:** Read the Excel dataset into a Pandas DataFrame.
2. **Missing-value handling:** Replace the dataset's `-200` missing-value marker with `NaN`.
3. **Datetime preparation:** Combine the date and time columns, convert them to a datetime index, and remove the original date/time columns.
4. **Time-based interpolation:** Interpolate missing observations using the time index and remove any remaining missing rows.
5. **Train-validation split:** Use the first 90% of each series for model fitting and the final 10% for validation.
6. **Forecasting:** Fit a SARIMAX model with order `(2, 1, 2)` and generate forecasts.
7. **Evaluation:** Calculate RMSE for each target series and generate a 48-step forecast.
8. **Submission output:** Save the predicted values in the supplied Excel submission format.

### Models and libraries

- **SARIMAX / ARIMA:** The notebook uses `statsmodels` SARIMAX with order `(2, 1, 2)` and no seasonal component.
- **Prophet:** Prophet is imported and a forecasting helper is defined in the notebook; however, the current execution loop calls the ARIMA branch. Do not interpret this notebook alone as a completed ARIMA-versus-Prophet comparison.

Main libraries: `pandas`, `numpy`, `matplotlib`, `statsmodels`, `scikit-learn`, `prophet`, and `openpyxl`.

### Files

```text
TSA-25/
└── Assignment-1/
    ├── Code.ipynb
    ├── P.S..pdf
    └── submission.xlsx
```

- `Code.ipynb` — preprocessing, forecasting and RMSE calculation.
- `P.S..pdf` — assignment brief, dataset description and evaluation requirements.
- `submission.xlsx` — forecast output / submission template.

---

## Assignment 2 — Data-Driven Stock Analysis using Time Series Models on StockGro

### Objective

Use historical NSE-listed stock data from **1 January 2020 to 31 December 2024** to forecast prices over a two-trading-day horizon and inform stock selection and capital allocation in StockGro's virtual trading environment. The assignment used a virtual capital limit of **₹10,00,000**.

### Stock universe

The report describes a diversified universe of 10 NSE-listed stocks spanning multiple sectors:

| Ticker | Sector |
|---|---|
| `RELIANCE.NS` | Energy |
| `INFY.NS` | IT |
| `HDFCBANK.NS` | Banking |
| `TCS.NS` | IT |
| `ITC.NS` | FMCG |
| `LT.NS` | Infrastructure |
| `SUNPHARMA.NS` | Pharmaceuticals |
| `MARUTI.NS` | Automotive |
| `ADANIGREEN.NS` | Renewable energy |
| `HINDUNILVR.NS` | FMCG |

The report states that selection considered sector representation, historical volatility and trends, popularity, and liquidity.

### Methodology

The accompanying report documents the following workflow:

1. **Historical data:** Obtain stock-price history using the `yfinance` Python library.
2. **Preprocessing:** Prepare the time series, address missing observations, check stationarity, and create chronological training and testing data. The assignment brief specifies a minimum six-month test period.
3. **Forecasting:** Compare ARIMA, Prophet, and LSTM approaches for a two-trading-day forecast.
4. **Evaluation:** Assess forecasts using MAPE, RMSE, and directional accuracy.
5. **Trend and volatility analysis:** Examine price trends and short-term volatility, including rolling volatility of returns.
6. **Portfolio construction:** Combine forecast-guided allocation with volatility-sensitive position sizing.
7. **Virtual execution:** Apply the resulting strategy in the StockGro Prophet league and review portfolio performance.

### Models and techniques

- **ARIMA:** A statistical time-series baseline; the report records an `(5, 1, 0)` order.
- **Prophet:** An additive forecasting model used for short-horizon prediction.
- **LSTM:** A sequence model using a 60-day input window to predict the next two days.
- **Portfolio allocation:** Forecast-driven ranking and volatility-aware sizing.
- **Evaluation metrics:** MAPE, RMSE, and directional accuracy.

### Reported example results

The final report includes the following model comparison for INFY:

| Model | MAPE | RMSE | Directional accuracy |
|---|---:|---:|---|
| ARIMA | 0.0083 | 12.56 | Yes |
| Prophet | 0.0921 | 29.03 | No |
| LSTM | 0.0045 | 10.14 | Yes |

The report identifies LSTM as the strongest of the three for this example. These are report-reported results, not a guarantee of future forecasting performance.

### Portfolio and StockGro results

The report describes an allocation based on forecasted mean returns and 10-day rolling volatility. It records:

- Virtual capital limit: ₹10,00,000
- Total turnover: ₹79,99,385.15
- Transaction charges: ₹7,614.85
- Net portfolio value: ₹79,76,297.61

The report also records selected profitable and losing trades and discusses the impact of diversification and volatility-aware sizing.

### Key takeaways documented in the report

- LSTM produced the closest forecasts in the illustrated INFY comparison.
- Prophet underperformed on the reported two-day horizon.
- Volatility-aware allocation and sector diversification were used to manage portfolio risk.
- Suggested extensions include log-return features, ensemble forecasting, and GARCH-based volatility modelling.

### Files

```text
TSA-25/
└── Assignment-2/
    ├── Code
    ├── P.S..pdf
    └── Report.docx
```

- `Code` — project code file included in the original repository.
- `P.S..pdf` — StockGro assignment problem statement.
- `Report.docx` — methodology, stock selection, forecast comparison, portfolio allocation, virtual execution results, and reflections.

---

## Repository Structure

```text
TSA-25/
├── Assignment-1/
│   ├── Code.ipynb
│   ├── P.S..pdf
│   └── submission.xlsx
├── Assignment-2/
│   ├── Code
│   ├── P.S..pdf
│   └── Report.docx
└── README.md
```

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib
- Statsmodels (SARIMAX / ARIMA)
- Prophet
- Scikit-learn
- LSTM (as documented in the Assignment 2 report)
- yfinance (historical stock-data source specified for Assignment 2)
- Excel / Jupyter Notebook

## How to Use

1. Clone or download this repository.
2. Open the relevant assignment folder.
3. Review the assignment brief before running or interpreting the work.
4. For Assignment 1, open `Code.ipynb` in Jupyter Notebook or Google Colab and provide the required AirQualityUCI Excel dataset when prompted.
5. For Assignment 2, review `Report.docx` for the documented methodology and results, and inspect the included `Code` file for the implementation.

> **Reproducibility note:** The original repository does not include the external AirQualityUCI source dataset or a clearly named stock-data export. Assignment 2's implementation is supplied as a file named `Code` without a visible extension. Check the file format and required dependencies before execution.

## Disclaimer

This repository documents educational time-series analysis and a virtual stock-market exercise. It is not investment advice, and the reported historical results should not be treated as predictions of future returns.
