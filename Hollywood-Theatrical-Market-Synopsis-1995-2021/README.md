# Hollywood Theatrical Market Synopsis 1995–2021

## Project Overview
A comprehensive data analysis of the **Hollywood theatrical box office market** from 1995 to 2021. The project examines annual ticket sales, top-grossing films, distributor market share, genre popularity, production methods, and MPAA rating trends.

## Folder Structure
```
Hollywood-Theatrical-Market-Synopsis-1995-2021/
├── Hollywood Theatrical Market Synopsis 1995 to 2021.ipynb   # Main notebook
├── AnnualTicketSales.csv
├── HighestGrossers.csv
├── PopularCreativeTypes.csv
├── TopDistributors.csv
├── TopGenres.csv
├── TopGrossingSources.csv
├── TopGrossingRatings.csv
├── TopProductionMethods.csv
└── README.md
```

## Key Insights
- Box office revenue peaked pre-2020, with a dramatic drop during the COVID-19 pandemic (2020–2021).
- Disney, Warner Bros., and Universal dominate distributor market share.
- Live action remains the most common production method; animated films punch above their weight in gross.
- PG-13 and PG rated films generate the highest box office revenues.
- Comic book adaptations and sequels (classified as "Based on Existing IP") are the top-grossing creative type.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static charts |
| Plotly | Interactive visualizations |

## Data Sources
- Multiple CSV files sourced from **The Numbers** (Nash Information Services):
  - Annual ticket sales, highest-grossing films, genre rankings, distributor rankings, production methods, MPAA ratings, and source material breakdowns — all spanning 1995 to 2021.

## How to Use
1. Open the `.ipynb` notebook in Jupyter Notebook.
2. Ensure all CSV files are in the same directory as the notebook.
3. Run all cells to reproduce the full market analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`.
