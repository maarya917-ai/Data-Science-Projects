# App Store Data Analysis with Python

## Project Overview
A comprehensive analysis of the **Apple App Store** dataset, exploring app categories, pricing strategies, user ratings, and size distributions. The project uses statistical and visual techniques to understand what makes an app successful.

## Folder Structure
```
App-Store-Data-Analysis-with-Python-main/
├── App Store Data Analysis.ipynb       # Main notebook
├── Dataset/
│   ├── AppleStore.csv                  # App metadata
│   └── appleStore_description.csv     # App descriptions
└── README.md
```

## Key Insights
- Free apps significantly outnumber paid apps, but paid apps tend to have slightly higher ratings.
- Games dominate the App Store in volume; productivity and education apps lead in average ratings.
- Apps with more supported devices and languages tend to receive better ratings.
- The PPS (Predictive Power Score) analysis reveals which features best predict app ratings.
- Size and content rating are important features influencing user perception.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Static visualizations |
| Seaborn | Statistical plots |
| scikit-learn | ML preprocessing |
| ppscore | Predictive power scoring |

## Data Sources
- **Kaggle**: `AppleStore.csv` — 7,197 apps with ratings, size, price, and category details.
- **Kaggle**: `appleStore_description.csv` — App descriptions and supported language counts.

## How to Use
1. Open `App Store Data Analysis.ipynb` in Jupyter Notebook.
2. Ensure both CSV files are in the `Dataset/` folder.
3. Run all cells sequentially.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `ppscore`.
