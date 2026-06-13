# adult-mortality-regression

# Predicting Adult Mortality Rate Using Environmental and Economic Indicators

## Overview
This project predicts adult mortality rate across countries using three key indicators:
- PM2.5 air pollution (mean annual exposure)
- Population density
- GDP per capita

Data is sourced from the **World Bank World Development Indicators (WDI)** for the year 2019, covering ~186 countries after cleaning.

## Problem Framing
This is a **regression** problem. The target variable is `AdultMortality` — a weighted average of male and female adult mortality rates (per 1,000 adults).

## Workflow
1. Data collection via World Bank API
2. Data preparation & EDA (scatterplot matrix, log transformation)
3. Exploratory OLS regression (univariate & multivariate)
4. Train-test split (80/20) + 5-fold cross validation

## Results
| Metric | Value |
|--------|-------|
| R² (test set) | 0.658 |
| MAE (original scale) | 42.3 deaths per 1,000 adults |
| Mean CV R² | 0.665 |

## How to Run
1. Open `notebook.ipynb` in Google Colab or Jupyter
2. Run all cells from top to bottom
3. Note: Cell 1 fetches data from World Bank API — this may take several minutes

## Dependencies
- `requests`
- `pandas`
- `numpy`
- `seaborn`
- `matplotlib`
- `statsmodels`
- `scikit-learn`
