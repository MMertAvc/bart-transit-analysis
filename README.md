# San Francisco BART Transit Analysis & Prediction

A comprehensive data analytics and machine learning project analyzing passenger traffic patterns across San Francisco Bay Area Rapid Transit (BART) stations using 13+ million ridership records from 2016–2017.

## Overview

This project uncovers actionable insights from BART commuter data:
- Busiest and least-used stations
- Peak travel hours and days
- Straight-line distance calculation between stations (Haversine formula)
- Predictive model for estimating commuter volume between any two stations

## Key Findings

| Insight | Result |
|---|---|
| Busiest station | Embarcadero (EMBR) |
| Busiest day | Wednesday |
| Morning peak | 6 AM – 9 AM |
| Evening peak | 4 PM – 6 PM |
| Total stations analyzed | 46 |
| Total records (2016–2017) | ~13.2 million rows |

## Model Comparison

13 regression algorithms were tested. Results sorted by R² score:

| Rank | Algorithm | R² Score |
|------|-----------|----------|
| 1 | Decision Tree Regressor | **0.934** |
| 2 | Extra Tree Regressor | ~0.91 |
| 3 | XGBoost Regressor | ~0.89 |
| 4 | Gradient Boosting | ~0.87 |
| 5 | KNeighbors Regressor | ~0.82 |
| ... | Linear, Ridge, Lasso, etc. | lower |

Best model: **Decision Tree Regressor** with **93.4% R²** accuracy.

## Tech Stack

- Python 3.8+
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- xgboost

## Project Structure

```
├── BART Project.ipynb     # Main analysis notebook
├── station_info.csv       # 46 BART station metadata
├── requirements.txt
└── README.md
```

> **Note:** The ridership CSV files (`date-hour-soo-dest-2016.csv`, `date-hour-soo-dest-2017.csv`) are excluded from this repo due to size (~430 MB total). Download them from [Kaggle – BART Ridership Dataset](https://www.kaggle.com/datasets/saulfuh/bart-ridership) and place them in the project root before running the notebook.

## Setup

```bash
git clone https://github.com/YOUR_USERNAME/bart-transit-analysis
cd bart-transit-analysis
pip install -r requirements.txt
# Download data files from Kaggle (see note above)
jupyter notebook "BART Project.ipynb"
```

## Dataset

| File | Description | Size |
|------|-------------|------|
| `date-hour-soo-dest-2016.csv` | 2016 hourly ridership records | ~322 MB |
| `date-hour-soo-dest-2017.csv` | 2017 hourly ridership records | ~107 MB |
| `station_info.csv` | Station names, abbreviations, coordinates | 13 KB |
