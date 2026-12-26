# 6BUIS017W — Coursework 2: Predicting Microsoft (MSFT) Stock Prices

**Module:** 6BUIS017W CRM & CM With Business Intelligence   
**Student ID:** 20232749 / w2151870  
**Submission Date:** 07 January 2027  

---

## Overview
This repository contains the Python code, extracted historical price data, processed features, and generated visualisations for **Task A: Predicting Microsoft (MSFT) Stock Prices**.

The project uses five complete years of daily adjusted closing prices for Microsoft (`MSFT`) to engineer technical indicators (`MA20`, `EMA20`, `MA50`, `RSI14`) and evaluate **Linear Regression** and **Random Forest Regressor** models against a **Naive Baseline** ($P_{t+1} = P_t$) using a strict chronological 80/20 split.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Task_A_cw2_(20232749_w2151870).py` | Full Python script (exported from Google Colab notebook) covering A1–A7 |
| `MSFT_5yr_raw.csv` | Raw 5-year daily adjusted MSFT OHLCV data (`2021-12-27` to `2026-12-24`, 1,255 rows) |
| `MSFT_features_aligned.csv` | Feature-engineered, target-aligned dataset (`2022-03-08` to `2026-12-23`, 1,205 rows) |
| `MSFT_test_predictions.csv` | Date-indexed test set actuals and predictions for all models (241 rows) |
| `A1_msft_5yr_price.png` | 5-year adjusted closing price line chart |
| `A5_lr_actual_vs_predicted.png` | Linear Regression actual vs. predicted chart (test period) |
| `A7_model_comparison.png` | Model comparison chart: Actual vs. Linear Regression vs. Random Forest |

---

## Dataset & Split Summary
* **Source:** Yahoo Finance via `yfinance` (`auto_adjust=True`)
* **Ticker:** `MSFT`
* **Raw Date Range:** `2021-12-27` to `2026-12-24` (1,255 trading days, 0 missing values)
* **Aligned Dataset:** 1,205 rows after dropping the first 49 warm-up rows (for `MA50`) and the final row (no next-day target)
* **Chronological Split (80/20):**
  * **Training Set:** 964 rows (`2022-03-08` to `2026-01-08`)
  * **Test Set:** 241 rows (`2026-01-09` to `2026-12-23`)
  * **Split Date:** `2026-01-09`
* **Random Seed:** `42`

---

## Test Set Results

| Model | Features | MAE (USD) | RMSE (USD) | $R^2$ |
| :--- | :--- | :---: | :---: | :---: |
| Naive Baseline | $P_{t+1} = P_t$ | 7.0055 | 9.8290 | 0.9671 |
| Linear Regression | `MA20`, `MA50` | 20.0071 | 26.4712 | 0.7617 |
| Random Forest | `MA20`, `EMA20`, `MA50`, `RSI14` | 13.5860 | 20.2135 | 0.8610 |

---

## Environment & Reproducibility

**Recorded Versions:**
* Python `3.13.18`
* `pandas==2.2.3`
* `numpy==2.4.6`
* `scikit-learn==1.6.1`
* `yfinance==0.2.66`

**How to Run:**
1. Clone this repository:
   ```bash
   git clone <YOUR_GITHUB_REPO_URL>
   cd <YOUR_REPO_FOLDER>
