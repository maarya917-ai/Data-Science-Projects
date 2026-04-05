# The Office EDA with Python

## Project Overview
An exploratory data analysis of **The Office (US)** TV series, examining episode ratings, viewership trends, director/writer influence, character mentions, and even Google search interest over time using pytrends.

## Folder Structure
```
The-Office-EDA-with-Python/
├── THE OFFICE EDA.ipynb   # Main notebook
├── Dataset/
│   └── the_office_series.csv.xls   # Episode-level data
└── README.md
```

## Key Insights
- The show peaks in viewership during Seasons 3–5, then gradually declines.
- Michael Scott's departure (Season 7) correlates with a noticeable ratings dip.
- Certain directors (e.g., Ken Kwapis) are associated with higher-rated episodes.
- Word clouds reveal the most frequent character names and dialogue themes.
- Google Trends data shows spikes in "The Office" searches during Netflix streaming news.
- SQL queries (via pandasql) are used for advanced filtering on the episode dataset.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static charts |
| Plotly | Interactive visualizations |
| WordCloud | Text frequency visualization |
| pandasql | SQL queries on DataFrames |
| holoviews | Advanced interactive plots |
| pytrends | Google Trends data fetching |

## Data Sources
- `Dataset/the_office_series.csv.xls` — episode-level data for all 9 seasons: episode title, director, writer, air date, season, IMDB rating, and viewership numbers.

## How to Use
1. Open `THE OFFICE EDA.ipynb` in Jupyter Notebook.
2. Ensure the dataset file is in the `Dataset/` folder.
3. Run all cells to reproduce EDA, SQL queries, and Google Trends fetching.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `wordcloud`, `pandasql`, `holoviews`, `pytrends`.
