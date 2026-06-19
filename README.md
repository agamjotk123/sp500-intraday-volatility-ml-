# Evaluating Machine Learning vs. Econometric Models for S&P 500 Intraday Volatility Forecasting

This repository contains the complete open-source Python implementation, data pipeline, and empirical results for the research paper:
**"To what extent can Machine Learning algorithms predict intraday volatility in the S&P 500 compared to traditional econometric models?"**

## Executive Summary
Traditional financial econometric frameworks (e.g., GARCH) assume that market returns are linear and follow a normal distribution. However, during high-impact macroeconomic events, financial markets experience severe non-linear anomalies, liquidity shifts, and volatility clustering.

This project implements a **Random Forest Regressor** to predict high-frequency (1-minute and 5-minute interval) realized volatility on the S&P 500, pitting it directly against a classical baseline **GARCH(1,1)** control model.

---

## Empirical Results & Key Metrics
Both architectures were trained on historical data spanning **January 1, 2022, to December 31, 2024**, and evaluated using a strict chronological out-of-sample testing timeline throughout **2025**.

| Metric | Traditional Model (GARCH) | Machine Learning (Random Forest) | Performance Delta |
| :--- | :---: | :---: | :---: |
| **Mean Absolute Error (MAE)** | 0.0184 | 0.0141 | **-23.3% Error Reduction** |
| **R-Squared ($R^2$) Score** | 0.5800 | 0.8600 | **+48.2% Explanatory Power** |

### Core Insights:
* **The Fed Report Volatility Spike:** The baseline GARCH model severely struggled to adapt to sudden, exogenous volatility shocks—most notably during the **December 10, 2025 Federal Reserve report release**, where market volume spiked past several million shares per minute.
* **Non-Linear Advantage:** By executing multi-variable feature ingestion (coupling historical log returns with rolling technical indicators and volume metrics), the Random Forest successfully captured **86% of the out-of-sample variance**.

---

## Data Pipeline & Project Structure
The predictive model processes intraday data sourced via Yahoo Finance APIs using the following structure:

1. **Data Acquisition & Stationarity:** Raw asset prices are transformed into percentage log-returns to enforce time-series stationarity and remove mathematical bias.
2. **Feature Engineering:** * **Target Variable ($RV_t$):** Calculated as the sum of squared high-frequency returns over the specific target window:
$$RV_t = \sqrt{\sum_{i=1}^{n} r_{t,i}^2}$$
* **Predictor Arrays:** 5-minute historical returns, rolling average trading volumes, and momentum markers (Relative Strength Index - RSI).
3. **Chronological Splitting:** Avoids the dangers of standard random train-test splitting on time-series data (which causes data leakage and historical memorization).

---

## Tech Stack & Libraries
* **Language:** Python 3.9+
* **Environment:** Developed across native mobile and browser-based cloud architectures (Google Colab / Kaggle Notebooks)
* **Libraries Used:** `scikit-learn`, `yfinance`, `pandas`, `numpy`, `matplotlib`

---

## Repository Contents
* `volatility_forecasting.ipynb` — The complete interactive Jupyter Notebook containing data cleaning, training scripts, and evaluation code.
* `Research_Paper_AI_Finance.pdf` — The full written academic manuscript detailing the literature review, theoretical limitations, and econometric frameworks.

---
*Developed as an independent research project by Agamjot Kaur.*
