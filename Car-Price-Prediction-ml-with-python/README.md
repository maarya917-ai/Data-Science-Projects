# Car Price Prediction with Machine Learning

## Project Overview
A machine learning project that predicts **used car prices** based on vehicle attributes such as engine size, mileage, fuel type, manufacturer, and more. Multiple regression models are trained and compared to find the best predictor.

## Folder Structure
```
Car-Price-Prediction-ml-with-python/
├── Car price prediction ML.ipynb   # Main notebook
├── dataset/
│   └── car_price_prediction.csv   # Vehicle listings dataset
└── README.md
```

## Key Insights
- Mileage, engine volume, and car age are the strongest predictors of price.
- XGBoost outperforms linear regression on this dataset due to non-linear feature interactions.
- Categorical encoding of manufacturer and fuel type is critical for model performance.
- Outlier removal and feature engineering (e.g., car age from production year) improve accuracy.
- Plotly visualizations show clear price distributions by brand and category.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | EDA visualizations |
| Plotly | Interactive charts |
| scikit-learn | Regression models, preprocessing |
| XGBoost | Gradient boosting regression |
| category_encoders | Encoding categorical variables |
| statsmodels | Statistical analysis |

## Data Sources
- **Kaggle**: `car_price_prediction.csv` — used car listings with features: manufacturer, model, production year, category, fuel type, engine volume, mileage, cylinders, gear type, drive wheels, and price.

## How to Use
1. Open `Car price prediction ML.ipynb` in Jupyter Notebook.
2. Ensure `dataset/car_price_prediction.csv` exists.
3. Run all cells to reproduce EDA, preprocessing, and model training.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn`, `xgboost`, `category_encoders`, `statsmodels`.
