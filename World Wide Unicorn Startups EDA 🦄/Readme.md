# World Wide Unicorn Startups EDA

## Project Overview
An exploratory data analysis of **global unicorn startups** — private companies valued at over $1 billion. The project examines geographic distribution, industry sectors, valuation trends, and the investors backing these companies.

## Folder Structure
```
World Wide Unicorn Startups EDA 🦄/
├── World Wide Unicorn Startups EDA 🦄.ipynb   # Main notebook
├── Dataset/
│   └── World_Wide_Unicorn_Startups.csv         # Unicorn company dataset
└── Readme.md
```

## Key Insights
- The USA and China together account for the majority of the world's unicorn companies.
- Fintech, Internet software, and E-commerce are the dominant unicorn industries.
- A few investors (Sequoia Capital, Tiger Global) appear in the portfolios of a disproportionate number of unicorns.
- Most unicorns achieved that status within 7–10 years of founding.
- Valuation distribution is extremely right-skewed — a handful of companies (ByteDance, SpaceX) dominate total value.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Bar and pie charts |
| Seaborn | Statistical visualizations |
| Plotly | Interactive choropleth maps and charts |

## Data Sources
- `Dataset/World_Wide_Unicorn_Startups.csv` — unicorn company records including company name, valuation, date joined, country, city, industry, and investor names.

## How to Use
1. Open `World Wide Unicorn Startups EDA 🦄.ipynb` in Jupyter Notebook.
2. Ensure the CSV file is in `Dataset/`.
3. Run all cells to reproduce the global analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`.
