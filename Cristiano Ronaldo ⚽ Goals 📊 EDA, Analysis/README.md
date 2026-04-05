# Cristiano Ronaldo Career Goals EDA & Analysis

## Project Overview
A comprehensive exploratory data analysis of **Cristiano Ronaldo's career goals** — covering all goals by competition, club, season, position, playing foot, and match type (home/away). The analysis celebrates one of football's greatest careers through data.

## Folder Structure
```
Cristiano Ronaldo ⚽ Goals 📊 EDA, Analysis/
├── Cristiano Ronaldo ⚽ Goals 📊 EDA, Analysis.ipynb   # Main notebook
├── Dataset/
│   ├── data.csv       # Goal-level data
│   └── overall.csv    # Career summary stats
└── README.md
```

## Key Insights
- Ronaldo scored the most goals during his time at **Real Madrid**, especially from the left-wing position.
- **Right foot** goals dominate, followed by headers and penalties.
- Goals peak in specific career phases, with clear seasonal trends.
- Home vs. away goal distribution shows consistency across venues.
- Career match-winning goals highlight his clutch performance ability.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Static charts |
| Seaborn | Statistical visualizations |
| Plotly | Interactive career timelines |
| Datetime | Date parsing and timeline analysis |

## Data Sources
- `Dataset/data.csv` — individual goal records (club, season, competition, position, type, minute).
- `Dataset/overall.csv` — career-level summary statistics.

## How to Use
1. Open the `.ipynb` notebook in Jupyter Notebook.
2. Ensure both CSV files are in the `Dataset/` folder.
3. Run all cells to reproduce the full career analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`.
