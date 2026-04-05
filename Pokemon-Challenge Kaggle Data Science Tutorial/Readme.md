# Pokemon — Kaggle Data Science Tutorial

## Project Overview
A **Kaggle data science tutorial** using the Pokemon dataset. The project performs EDA on Pokemon stats and combat data, exploring type advantages, base stat distributions, and battle outcome patterns.

## Folder Structure
```
Pokemon-Challenge Kaggle Data Science Tutorial/
├── Pokemon- Weedle's Cave Data Science Tutorial.ipynb   # Main notebook
├── Dataset/
│   ├── pokemon.csv     # Pokemon base stats and types
│   ├── combats.csv     # Pokemon battle records
│   └── tests.csv       # Test battle data
├── graph.png
└── Readme.md
```

## Key Insights
- Legendary Pokemon have substantially higher base stats across all categories.
- Certain types (Dragon, Steel, Psychic) are statistically stronger in battles.
- Speed is often the deciding factor in combat outcomes when other stats are balanced.
- HP, Attack, and Defense show normal-like distributions across non-legendary Pokemon.
- Combat win rates align closely with total base stat comparisons.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and exploration |
| NumPy | Numerical operations |
| Matplotlib | Charts and comparisons |
| Seaborn | Statistical visualizations |

## Data Sources
- `Dataset/pokemon.csv` — 800 Pokemon with stats (HP, Attack, Defense, Speed, etc.) and type info.
- `Dataset/combats.csv` — recorded battles between Pokemon pairs with winner labels.
- `Dataset/tests.csv` — test dataset for prediction evaluation.

## How to Use
1. Open `Pokemon- Weedle's Cave Data Science Tutorial.ipynb` in Jupyter Notebook.
2. Ensure all three CSV files are in `Dataset/`.
3. Run all cells to follow the tutorial and reproduce results.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`.
