# Restaurant Recommender System with Python

## Project Overview
An **NLP-based restaurant recommendation system** that analyzes customer reviews and restaurant metadata to suggest similar dining options. Uses text similarity and sentiment analysis to power recommendations.

## Folder Structure
```
Restaurant_Recommender_System_with_Python/
├── Restaurant Recommender System.ipynb   # Main notebook
├── DataSet/
│   ├── Restaurant names and Metadata.csv   # Restaurant info
│   └── Restaurant reviews.csv             # Customer reviews
└── README.md
```

## Key Insights
- TF-IDF vectorization of customer reviews enables similarity-based restaurant matching.
- Sentiment analysis on reviews reveals overall restaurant quality signals.
- Restaurants with consistent positive reviews cluster together in similarity space.
- Cosine similarity effectively identifies restaurants with overlapping cuisine styles and ambiance.
- NLTK preprocessing (stopwords, stemming) improves recommendation relevance.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data manipulation |
| NumPy | Matrix operations |
| Matplotlib / Seaborn | Visualizations |
| scikit-learn | TF-IDF, cosine similarity |
| NLTK | Text preprocessing |
| re | Regular expressions for cleaning |

## Data Sources
- `DataSet/Restaurant names and Metadata.csv` — restaurant names, cuisines, and metadata.
- `DataSet/Restaurant reviews.csv` — customer-written reviews for each restaurant.

## How to Use
1. Open `Restaurant Recommender System.ipynb` in Jupyter Notebook.
2. Ensure both CSV files are in the `DataSet/` folder.
3. Run all cells to build the recommender and explore results.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `nltk`.
