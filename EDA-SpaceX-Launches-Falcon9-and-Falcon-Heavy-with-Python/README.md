# SpaceX Falcon 9 & Falcon Heavy Launches EDA

## Project Overview
An exploratory data analysis of **SpaceX rocket launch data**, covering Falcon 9 and Falcon Heavy missions. The project examines launch success rates, payload trends, orbit types, and launch site performance over time.

## Folder Structure
```
EDA-SpaceX-Launches-Falcon9-and-Falcon-Heavy-with-Python/
├── EDA SpaceX Launches Falcon9 and Falcon Heavy.ipynb   # Main notebook
├── dataset/
│   ├── SpaceX_Falcon9.csv
│   └── Falcon 9 and Falcon Heavy launches .csv
└── README.md
```

## Key Insights
- Launch success rates have improved significantly year-over-year as SpaceX iterated.
- LEO (Low Earth Orbit) is the most common target orbit for Falcon 9 payloads.
- Cape Canaveral and Kennedy Space Center handle the majority of launches.
- Heavier payloads correlate with specific orbit types (GTO for communications satellites).
- Word clouds reveal the most common mission and customer descriptors.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static visualizations |
| Plotly | Interactive charts and maps |
| WordCloud | Text frequency visualization |
| IPython | Display utilities |

## Data Sources
- `dataset/SpaceX_Falcon9.csv` — Falcon 9 launch records.
- `dataset/Falcon 9 and Falcon Heavy launches .csv` — Combined launch history with payload, orbit, outcome, and site data.

## How to Use
1. Open `EDA SpaceX Launches Falcon9 and Falcon Heavy.ipynb` in Jupyter Notebook.
2. Ensure both CSV files are in the `dataset/` folder.
3. Run all cells sequentially.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `wordcloud`.
