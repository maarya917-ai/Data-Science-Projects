# NBA Draft Player Data Analysis 1989–2021

## Project Overview
A data analysis of **NBA Draft picks from 1989 to 2021**, examining how draft position, college background, and player attributes correlate with professional career outcomes and performance statistics.

## Folder Structure
```
NBA-Draft-Player-Data-Analysis-1989-2021/
├── NBA Draft Player Data Analysis 1989-2021.ipynb   # Main notebook
├── Dataset/
│   └── nbaplayersdraft.csv   # Draft player records
├── animation/                # Animated visualizations
└── README.md
```

## Key Insights
- Top-3 picks have significantly higher career success rates than later-round selections.
- Certain colleges (Duke, Kentucky, Kansas) consistently produce top draft picks.
- Guard and forward positions dominate early draft rounds across all eras.
- Missing data patterns (visualized with missingno) reveal career data gaps for older players.
- Animated plots illustrate how draft trends have evolved across decades.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Plotly | Interactive and animated charts |
| missingno | Missing data visualization |

## Data Sources
- `Dataset/nbaplayersdraft.csv` — NBA draft records from 1989 to 2021, including player name, team, pick number, college, nationality, and career stats.

## How to Use
1. Open `NBA Draft Player Data Analysis 1989-2021.ipynb` in Jupyter Notebook.
2. Ensure `Dataset/nbaplayersdraft.csv` is in place.
3. Run all cells to reproduce the full analysis and animations.
4. Requires: `pandas`, `numpy`, `plotly`, `missingno`.
