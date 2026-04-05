# World Happiness Report 2021 — Data Analysis

## Project Overview
A data analysis of the **World Happiness Report 2021**, exploring which countries are happiest and what factors (GDP, social support, freedom, generosity, health, corruption) drive happiness scores globally.

## Folder Structure
```
World-Happiness-Report-2021-Data-Analysis-Using-Python/
├── World Happiness Report 2021 .ipynb   # Main notebook
├── world-happiness-report-2021.csv      # 2021 report data
└── world-happiness-report.csv           # Historical report data
```

## Key Insights
- Finland consistently ranks as the world's happiest country; Afghanistan and Zimbabwe rank lowest.
- GDP per capita and social support show the strongest positive correlations with happiness scores.
- Freedom to make life choices is a key differentiator between high and mid-ranked countries.
- Nordic and Western European countries dominate the top 20 rankings.
- Perceptions of corruption are inversely correlated with happiness — lower corruption, higher scores.
- Historical data shows some countries improving significantly over multiple report years.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and analysis |
| NumPy | Numerical operations |
| Matplotlib | Charts and scatter plots |
| Seaborn | Correlation heatmaps and distributions |

## Data Sources
- `world-happiness-report-2021.csv` — 2021 World Happiness Report with happiness scores and contributing factor scores for 149 countries.
- `world-happiness-report.csv` — multi-year historical happiness data for trend analysis.

## How to Use
1. Open `World Happiness Report 2021 .ipynb` in Jupyter Notebook.
2. Ensure both CSV files are in the same directory as the notebook.
3. Run all cells to reproduce the full analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`.
