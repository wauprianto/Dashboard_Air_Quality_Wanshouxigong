# Air Quality Dashboard — Wanshouxigong Station

Interactive exploratory analysis of air quality and weather observations, focusing on 2015.

**Portfolio focus:** Data cleaning, time-series analysis, exploratory visualization and environmental analytics.

## Features

- Date and PM2.5 AQI category filters.
- Summary metrics for PM2.5, rainfall and NO2.
- Monthly and hourly trends, weather correlations and category distributions.

## Stack

Python, Streamlit, pandas, NumPy, Matplotlib and Seaborn.

## Run locally

```sh
git clone https://github.com/wauprianto/Dashboard_Air_Quality_Wanshouxigong.git
cd Dashboard_Air_Quality_Wanshouxigong
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
streamlit run dashboard.py
```

## Repository structure

- `dashboard.py` — Streamlit entrypoint.
- `PRSA_Data_Wanshouxigong_20130301-20170228.csv` — source observations; keep next to the dashboard script.
- `App.jsx` — separate React interface experiment; this README uses the working-directory Python entrypoint.

## Interpretation

This is an exploratory educational dashboard, not a calibrated air-quality forecasting or official health advisory service. Check source data provenance, missing values, station coverage and AQI thresholds when interpreting charts. No automated test suite is currently present.
