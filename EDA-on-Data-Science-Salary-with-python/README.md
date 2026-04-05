# Data Science Salary EDA with Python

## Project Overview
An exploratory data analysis of **global data science salaries**, examining how compensation varies by job title, experience level, company size, employment type, employee location, and remote work ratio.

## Folder Structure
```
EDA-on-Data-Science-Salary-with-python/
├── EDA on DATA SCIENCE SALARY.ipynb   # Main notebook
├── dataset/
│   └── ds_salaries.csv                # Salary dataset
└── README.md
```

## Key Insights
- Senior and expert-level roles command significantly higher salaries across all job titles.
- Data Engineers and ML Engineers tend to earn more than pure Data Analysts.
- US-based companies offer the highest salaries, with a clear geographic pay gap.
- Fully remote positions have proliferated and can match or exceed in-person compensation.
- Large companies pay more on average, but mid-size companies show competitive salaries for senior roles.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data wrangling |
| NumPy | Computations |
| Matplotlib / Seaborn | Static visualizations |
| Plotly | Interactive charts and choropleth maps |
| WordCloud | Job title frequency visualization |
| country_converter / pycountry | Country name standardization |

## Data Sources
- **Kaggle**: `ds_salaries.csv` — salary records from data science professionals worldwide (2020–2022), including work year, experience level, employment type, job title, salary in USD, company location, and remote ratio.

## How to Use
1. Open `EDA on DATA SCIENCE SALARY.ipynb` in Jupyter Notebook.
2. Place `ds_salaries.csv` inside the `dataset/` folder.
3. Run all cells to reproduce the analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `wordcloud`, `country_converter`, `pycountry`.
