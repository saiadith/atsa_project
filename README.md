# Monthly PM2.5 Time-Series Analysis — New Delhi (OpenAQ)

A time-series forecasting and statistical analysis project examining ~10 years of monthly $\text{PM}_{2.5}$ air quality data in New Delhi, fetched live from the OpenAQ API.

## Overview
- **Data Source:** Live daily readings from OpenAQ API v3 (Sensor `23534`), spanning November 2016 to January 2026 (`3,234` daily records resampled to `111` monthly observations).
- **Preprocessing:** Removes negative readings, fills missing daily timestamps via time interpolation, caps extreme outliers at the 99.5th percentile, resamples to calendar-monthly means (`MS`), and applies a `log1p` transformation to stabilize variance and reduce skewness.
- **Analysis & Modeling:** Includes exploratory data analysis (seasonality boxplots, distribution checks against the WHO guideline of $15\ \mu\text{g/m}^3$), statistical decomposition/stationarity testing, and time-series forecasting using classical statistical models (ARIMA, SARIMA) alongside deep learning sequence models (SimpleRNN, LSTM, GRU).

## Tech Stack
- **Data & Numerics:** `pandas`, `numpy`, `requests`, `scikit-learn`
- **Statistical Modeling:** `statsmodels` (ADF, ACF/PACF, Seasonal Decompose, ARIMA, SARIMAX, Ljung-Box)
- **Deep Learning:** `tensorflow` / `keras` (`SimpleRNN`, `LSTM`, `GRU`)
- **Visualization:** `matplotlib`, `seaborn`

## Setup & Usage
1. **Install dependencies:**
   ```bash
   pip install numpy pandas requests matplotlib seaborn statsmodels scikit-learn tensorflow
   ```
2. **Configure API Key:**
   Replace the `OPENAQ_API_KEY` variable in the setup cell with your own OpenAQ v3 API key (avoid committing active keys to public repositories).
3. **Run the Notebook:**
   Execute the cells sequentially to fetch the latest sensor data, generate EDA visualizations, and train/evaluate the forecasting models.
