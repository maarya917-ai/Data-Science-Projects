# Movie Industry EDA

## Project Overview
An exploratory data analysis of the **global movie industry** from 1980 to 2020. The project investigates budget distributions, box office revenues, genre profitability, and the impact of MPAA ratings and critic scores on commercial success.

## Folder Structure
```
Movie Industry EDA 🎥🎬/
├── Movie Industry EDA 🎥🎬.ipynb   # Main notebook
├── Dataset/
│   └── movies.csv                  # Movie dataset
└── README.md
```

## Key Insights
- *Avengers: Endgame* tops the highest budget list; *Paranormal Activity* is among the lowest.
- *Avatar* is one of the all-time highest-grossing films.
- Thriller and horror genres consistently achieve high profit percentages relative to budget.
- Comedy films were the most produced genre across the 40-year period.
- PG-13 action films represent the most commercially reliable segment.
- Revenue correlates positively with critic score for mainstream films.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and cleaning |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static visualizations |
| hvplot / panel | Interactive dashboards |

## Data Sources
- `Dataset/movies.csv` — movie dataset with title, genre, budget, gross, score, rating, company, and release year (1980–2020), sourced from Kaggle.

## How to Use
1. Open `Movie Industry EDA 🎥🎬.ipynb` in Jupyter Notebook.
2. Ensure `Dataset/movies.csv` is in place.
3. Run all cells to reproduce the full EDA.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `hvplot`, `panel`.
