# WNBA Draft Player Data Analysis 1997–2022

## Project Overview
A data analysis of **WNBA Draft picks from 1997 to 2022**, examining how draft position, college programs, and player attributes predict career success in professional women's basketball.

## Folder Structure
```
WNBA-Draft-Player-DataAnalysis-1997-2022/
├── WNBA Draft Player Data Analysis (1997 - 2022).ipynb   # Main notebook
├── Dataset/
│   └── wnbadraft.csv   # Draft records
├── WNBA_Draft_Animation/                                 # Animated outputs
└── README.md
```

## Key Insights
- Top-5 picks have significantly longer and more productive WNBA careers on average.
- UConn, Tennessee, and Notre Dame are the top college feeder programs for WNBA talent.
- Guard positions dominate early rounds; forwards and centers are selected more evenly throughout.
- Missing data patterns reveal gaps in career stats for players who did not make rosters.
- Word clouds highlight the most represented colleges and states of origin.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static visualizations |
| Plotly | Interactive and animated charts |
| WordCloud | College and origin visualization |
| missingno | Missing data visualization |

## Data Sources
- `Dataset/wnbadraft.csv` — WNBA draft records 1997–2022, including player name, college, pick number, team, position, and career stats.

## How to Use
1. Open `WNBA Draft Player Data Analysis (1997 - 2022).ipynb` in Jupyter Notebook.
2. Ensure `Dataset/wnbadraft.csv` is in place.
3. Run all cells to reproduce the analysis and animations.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `wordcloud`, `missingno`.
