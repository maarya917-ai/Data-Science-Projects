# Spotify Song EDA & Recommendation System

## Project Overview
A Spotify music analysis and recommendation project that explores **audio feature patterns** across genres and builds a song recommendation engine using similarity metrics. Also includes genre classification using machine learning.

## Folder Structure
```
Spotify-Song-Prediction-and-Recommendation-System/
├── Spotify- Song Eda and Recommendation System.ipynb   # Main notebook
├── genres_v2.csv     # Songs with genre labels and audio features
├── playlists.csv     # Playlist-level data
└── README.md
```

## Key Insights
- Audio features like `danceability`, `energy`, `valence`, and `tempo` differ significantly across genres.
- Dance and pop music score highest on danceability; classical scores lowest.
- High-energy songs tend to have higher loudness and faster tempo.
- Cosine similarity on audio feature vectors powers the recommendation engine.
- K-means clustering reveals natural genre groupings in the audio feature space.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static visualizations |
| Plotly | Interactive feature comparisons |
| scikit-learn | Clustering, classification, similarity |
| scipy | Distance metrics |

## Data Sources
- `genres_v2.csv` — ~42,000 Spotify songs with audio features (danceability, energy, key, loudness, speechiness, acousticness, tempo, etc.) and genre labels.
- `playlists.csv` — playlist-level aggregations.

## How to Use
1. Open `Spotify- Song Eda and Recommendation System.ipynb` in Jupyter Notebook.
2. Ensure both CSV files are in the same directory.
3. Run all cells to explore EDA and test the recommender.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn`, `scipy`.
