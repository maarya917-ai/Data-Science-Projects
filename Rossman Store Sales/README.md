# Rossman Store Sales Analysis & Prediction

## Project Overview
A **retail sales forecasting project** based on the Rossmann Store Sales Kaggle competition. The analysis explores sales patterns across hundreds of drug stores in Germany and builds predictive models to forecast future daily sales.

## Folder Structure
```
Rossman Store Sales/
├── Rossman Store Sales.ipynb   # Main notebook
├── Dataset/
│   ├── train.csv               # Historical sales data
│   ├── test.csv                # Test set for forecasting
│   ├── store.csv               # Store metadata
│   ├── train_model.csv
│   ├── test_model.csv
│   └── sample_submission.csv
└── README.md
```

## Key Insights
- Sales exhibit strong weekly seasonality — weekends show markedly different patterns.
- School holidays and state holidays significantly influence daily sales volumes.
- Store type and assortment level are key predictors of baseline sales.
- The distance to the nearest competitor affects performance for certain store types.
- Random Forest outperforms Linear Regression and Decision Tree for this forecasting task.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and feature engineering |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Time series and distribution plots |
| scikit-learn | Linear Regression, Random Forest, Decision Tree |
| scipy | Statistical analysis |

## Data Sources
- **Kaggle**: Rossmann Store Sales competition data.
  - `train.csv` — daily sales for 1,115 stores over ~2.5 years.
  - `test.csv` — forecast period data.
  - `store.csv` — store-level features (type, assortment, competition distance, promo info).

## How to Use
1. Open `Rossman Store Sales.ipynb` in Jupyter Notebook.
2. Ensure all CSV files are in the `Dataset/` folder.
3. Run all cells to reproduce EDA, feature engineering, and model training.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`.
