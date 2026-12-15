# Telewire Network Analytics: Flagging Unusual LTE Cell-Tower Traffic

[![Lint](https://github.com/Rajdeep-Sutariya/lte-traffic-anomaly-detection/actions/workflows/lint.yml/badge.svg)](https://github.com/Rajdeep-Sutariya/lte-traffic-anomaly-detection/actions/workflows/lint.yml)

**Business question:** Which LTE cells and time slots show *unusual* traffic behaviour, so a network operations team can investigate them early and reallocate capacity before customers notice?

This project takes raw cell-tower KPI data, cleans it, trains a classification model that flags unusual records, and serves the results in a Flask web app. An analyst uploads a CSV and gets predictions plus charts broken down by cell and by time of day.

## Key results

| Metric (30% hold-out test set, 11,040 records) | Value |
|---|---|
| Accuracy | **98.0%** |
| Precision (flagged records that really were unusual) | **97.0%** |
| Recall (unusual records the model caught) | **95.7%** |
| F1 score | 96.3% |
| Baseline: always predict "usual" | 72.4% accuracy, 0% recall |

Confusion matrix:

| | Predicted usual | Predicted unusual |
|---|---|---|
| **Actually usual** | 7,901 | 91 |
| **Actually unusual** | 131 | 2,917 |

In practice, out of every 100 alerts the model raises, about 97 point at a real unusual period. It misses about 4 in 100 unusual periods.

> These figures come from re-running the training pipeline (`dtModel.py`, 70/30 split, `random_state=5`). Decision trees vary slightly between runs, so you may see differences in the decimals.

## What the data shows

- **Dataset:** 36,904 cell-tower records with 14 columns: time slot, cell ID, uplink/downlink PRB usage, mean and max throughput, and mean and max connected users. After removing 106 duplicate rows, **36,798 records** remain, covering **33 cells** and **96 fifteen-minute time slots**.
- **27.7% of records are labelled unusual.** That is common enough that operations teams need a filter, not manual review.
- **Unusual behaviour rises in the afternoon and evening.** The unusual rate sits around 26–28% from midnight to 14:00 and climbs to 28–29% between 15:00 and 23:00.
- **Some cells need more attention than others.** Cell `2ALTE` has the highest unusual rate (30.7%) and `7VLTE` the lowest (25.2%).
- **"Unusual" doesn't mean "busy".** Unusual periods have *lower* average uplink PRB usage (6.2 vs 8.5) and lower downlink throughput (0.48 vs 0.59) than usual ones. A simple "high load" threshold rule would miss them, which is why a model is needed.

## Approach

1. **Data cleaning** (`dtModel.py`): removed duplicates, converted mistyped numeric columns, and filled missing user-count values with column means.
2. **Exploratory analysis:** class balance, histograms, box plots for outliers, and a correlation heatmap.
3. **Modelling:** a scikit-learn `Pipeline` with a `ColumnTransformer` (mean imputation + scaling for numeric KPIs, one-hot encoding for cell ID and time slot) feeding a Decision Tree classifier.
4. **Delivery** (`app.py`): a Flask web app with login. Users upload a CSV and get predictions per record plus charts of unusual vs usual traffic by cell and by time (Chart.js).

## Tech stack
Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Flask · SQLite (SQLAlchemy) · Chart.js

## Project structure
```
app.py               Flask web app (upload, predictions, analysis dashboard)
dtModel.py           data cleaning, EDA and model training
dtPrediction.py      batch prediction on the test set
Models/              trained pipeline used by the app + user model
data/datasets/       raw, cleaned, train and test data
data/Uploaded_Here/  sample CSVs to try the upload feature
templates/, static/  web front end
```

## Run it locally
The saved model was trained with scikit-learn 1.0.2, so use **Python 3.9 or 3.10**.

```bash
git clone https://github.com/Rajdeep-Sutariya/lte-traffic-anomaly-detection.git
cd lte-traffic-anomaly-detection
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000, register an account, and upload `data/Uploaded_Here/X_test.csv` to see predictions and the analysis dashboard.

## Limitations and next steps
- The time-of-day and cell differences above are descriptive. A next step is to test whether they're statistically significant.
- Compare the Decision Tree with Random Forest and gradient boosting, and use cross-validation instead of a single split.
- Add a cost view: what a missed unusual period costs compared with a false alarm, so the alert threshold can be set on business terms.
- Retrain the model on a current scikit-learn version.
