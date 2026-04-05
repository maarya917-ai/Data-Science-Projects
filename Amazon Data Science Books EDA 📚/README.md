# Amazon Data Science Books EDA

## Project Overview
An exploratory data analysis (EDA) of **946 Amazon books** related to data science, machine learning, Python, statistics, and deep learning. The dataset was obtained by scraping Amazon, and the analysis uncovers trends in book ratings, popular publishers, reader language preferences, and pricing.

## Folder Structure
```
Amazon Data Science Books EDA 📚/
├── Amazon Data Science Books EDA 📚.ipynb   # Main notebook
├── Dataset/
│   └── final_book_dataset_kaggle.csv        # Scraped Amazon book data
└── README.md
```

## Key Insights
- The book with the most reviews also has ~81% five-star ratings, confirming quality correlations.
- English dominates as the preferred language, with a few other languages represented.
- Average reviews for data science books cluster between 3.5 and 5 stars.
- A small number of publishers dominate the most-reviewed titles.
- Significant price variation exists — the dataset captures both the cheapest and most expensive books.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Bar charts and visualizations |
| Seaborn | Statistical plots |

## Data Sources
- **Kaggle**: `final_book_dataset_kaggle.csv` — 946 Amazon books scraped across data science and ML categories, including title, author, publisher, price, rating, and review counts.

## How to Use
1. Open `Amazon Data Science Books EDA 📚.ipynb` in Jupyter Notebook.
2. Ensure `Dataset/final_book_dataset_kaggle.csv` is in the correct relative path.
3. Run all cells to reproduce the full analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`.
