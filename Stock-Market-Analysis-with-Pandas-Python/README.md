# Stock Market Analysis with Pandas & Python

## Project Overview
A financial data analysis comparing the **stock performance of Tesla, Ford, and GM** using historical price data. The project covers price trends, trading volume, moving averages, and comparative return analysis.

## Folder Structure
```
Stock-Market-Analysis-with-Pandas-Python/
├── Stock Market.ipynb   # Main notebook
├── Tesla_Stock.csv
├── Ford_Stock.csv
├── GM_Stock.csv
└── README.md
```

## Key Insights
- Tesla's stock exhibits extreme volatility and growth relative to Ford and GM.
- Ford and GM show more stable, correlated price movements typical of traditional automakers.
- Trading volume spikes for Tesla often precede or follow major price movements.
- Rolling 50-day and 200-day moving averages highlight trend direction for each stock.
- Daily return distributions reveal Tesla's higher risk/reward profile.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Time series data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Candlestick and line charts |
| mpl_finance | Candlestick visualizations |
| pandas_datareader | Financial data access |
| Datetime | Date parsing |

## Data Sources
- `Tesla_Stock.csv`, `Ford_Stock.csv`, `GM_Stock.csv` — historical daily OHLCV (Open, High, Low, Close, Volume) stock data sourced via Yahoo Finance / pandas_datareader.

## How to Use
1. Open `Stock Market.ipynb` in Jupyter Notebook.
2. Ensure all three CSV files are in the same directory.
3. Run all cells to reproduce the full analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `mpl_finance`, `pandas_datareader`.
