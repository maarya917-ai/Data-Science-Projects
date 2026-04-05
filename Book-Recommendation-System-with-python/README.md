# Book Recommendation System with Python

## Project Overview
A **content-based book recommendation system** built using natural language processing and collaborative filtering techniques. Given a book title, the system recommends similar books by analyzing text features, ratings, and metadata.

## Folder Structure
```
Book-Recommendation-System-with-python/
├── BookRecommendationSystem.ipynb   # Main notebook
└── README.md
```

## Key Insights
- Content-based filtering uses book metadata (title, author, genre) to compute similarity scores.
- TF-IDF vectorization and cosine similarity power the recommendation engine.
- NLTK preprocessing (tokenization, stopword removal) cleans text features before vectorization.
- Collaborative filtering can be extended using user-item rating matrices.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Matrix operations |
| scikit-learn | TF-IDF, cosine similarity |
| NLTK | Text preprocessing |
| Matplotlib | Visualizations |
| PIL / requests | Cover image display |

## Data Sources
- Book dataset from Kaggle — includes book titles, authors, ISBNs, ratings, and genres.

## How to Use
1. Open `BookRecommendationSystem.ipynb` in Jupyter Notebook.
2. Run all cells to build and test the recommendation engine.
3. Modify the query book title in the last cell to get personalized recommendations.
4. Requires: `pandas`, `numpy`, `scikit-learn`, `nltk`, `matplotlib`, `PIL`, `requests`.
