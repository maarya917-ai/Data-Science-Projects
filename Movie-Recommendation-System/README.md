# Movie Recommendation System with Machine Learning

## Project Overview
A **content-based movie recommendation system** that suggests similar films based on plot summaries. Built using the TMDB 5000 movie dataset, it applies TF-IDF vectorization and cosine similarity to find movies with comparable storylines.

## Folder Structure
```
Movie-Recommendation-System/
├── Movie Recommendation System with Machine Learning.ipynb   # Main notebook
├── Dataset/
│   ├── tmdb_5000_movies.csv     # Movie metadata
│   └── tmdb_5000_credits.csv    # Cast and crew data
└── README.md
```

## Key Insights
- Plot summary text is vectorized using TF-IDF and compared via cosine similarity.
- A reverse mapping of movie titles to indices enables fast lookups.
- The system successfully returns thematically related films for well-known titles (e.g., *Spy Kids*).
- Content-based filtering works without needing user interaction history.
- Can be extended with cast/crew features for a richer hybrid recommender.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Matrix operations |
| scikit-learn | TF-IDF vectorizer, cosine similarity |

## Data Sources
- **Kaggle / TMDB**: `tmdb_5000_movies.csv` — movie metadata (overview, genres, keywords, cast).
- **Kaggle / TMDB**: `tmdb_5000_credits.csv` — cast and crew information.

## How to Use
1. Open `Movie Recommendation System with Machine Learning.ipynb` in Jupyter Notebook.
2. Place both CSV files in the `Dataset/` folder.
3. Run all cells to build the recommendation engine.
4. Change the movie title input in the last cell to get your own recommendations.
5. Requires: `pandas`, `numpy`, `scikit-learn`.
