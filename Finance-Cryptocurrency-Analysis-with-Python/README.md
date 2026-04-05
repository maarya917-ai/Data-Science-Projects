# Cryptocurrency Finance Analysis with Python

## Project Overview
A data analysis project exploring **cryptocurrency price history and market trends** for multiple coins. The project covers price movements, volatility, trading volume, and comparative analysis across different cryptocurrencies.

## Folder Structure
```
Finance-Cryptocurrency-Analysis-with-Python/
├── Python For Finance Cryptocurrency Analysis.ipynb   # Main notebook
├── Python For Finance Cryptocurrency Analysis.pdf     # Exported PDF version
├── Dataset/
│   ├── coin_NEM.csv
│   ├── coin_EOS.csv
│   ├── coin_Monero.csv
│   ├── coin_Polkadot.csv
│   ├── coin_USDCoin.csv
│   └── ...                                            # Additional coin CSVs
└── README.md
```

## Key Insights
- Bitcoin and Ethereum show the strongest long-term price growth, with extreme volatility peaks in 2017 and 2021.
- Stablecoins like USD Coin maintain near-constant value relative to volatile altcoins.
- Trading volume spikes correlate with major price movements across most coins.
- Correlation analysis reveals that many altcoins move in tandem with Bitcoin.
- Rolling averages smooth short-term noise and reveal underlying trends.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and time series manipulation |
| NumPy | Numerical computations |
| Matplotlib | Price and volume charts |
| Seaborn | Correlation heatmaps |
| scikit-learn | Preprocessing and analysis |

## Data Sources
- **Kaggle**: Individual CSV files per cryptocurrency (NEM, EOS, Monero, Polkadot, USD Coin, and others) containing date, open, high, low, close, volume, and market cap.

## How to Use
1. Open `Python For Finance Cryptocurrency Analysis.ipynb` in Jupyter Notebook.
2. Place all coin CSV files in the `Dataset/` folder.
3. Run all cells to reproduce the analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`.
