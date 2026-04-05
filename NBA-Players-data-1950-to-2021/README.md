# NBA Players Data Analysis 1950–2021

## Project Overview
A historical analysis of **NBA player statistics spanning 1950 to 2021**, covering performance evolution, position trends, physical attribute changes, and career benchmarks across seven decades of professional basketball.

## Folder Structure
```
NBA-Players-data-1950-to-2021/
├── NBA Players data (1950 to 2021).ipynb   # Main notebook
├── player_data.csv                         # Player biographical data
├── seasons_stats.csv                       # Season-by-season stats
└── README.md
```

## Key Insights
- Player height and weight have gradually increased over the decades, reflecting athletic evolution.
- Three-point shooting became a dominant strategy only after the 1980s.
- Points, assists, and rebounds per game show era-specific patterns tied to rule changes.
- Clustering analysis can identify player archetypes (scorer, playmaker, big man).
- Career length distributions reveal how average tenure has changed over time.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Numerical computations |
| Matplotlib / Seaborn | Static charts |
| Plotly | Interactive visualizations |
| scikit-learn | Clustering and preprocessing |
| scipy | Statistical tests |
| missingno | Missing data visualization |

## Data Sources
- `player_data.csv` — biographical info: name, position, height, weight, college, birth year, career years.
- `seasons_stats.csv` — per-season statistics: points, rebounds, assists, FG%, 3P%, and more (1950–2021).

## How to Use
1. Open `NBA Players data (1950 to 2021).ipynb` in Jupyter Notebook.
2. Ensure both CSV files are in the same directory as the notebook.
3. Run all cells to reproduce the analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn`, `scipy`, `missingno`.
