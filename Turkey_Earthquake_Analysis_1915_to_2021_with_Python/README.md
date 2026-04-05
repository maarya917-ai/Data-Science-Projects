# Turkey Earthquake Analysis 1915–2021

## Project Overview
A comprehensive analysis of **earthquakes in Turkey from 1915 to 2021**, including magnitude distributions, geographic clustering, temporal trends, and an animated heatmap visualizing seismic activity over time.

## Folder Structure
```
Turkey_Earthquake_Analysis_1915_to_2021_with_Python/
├── Turkey Earthquake Analysis (1915-2021).ipynb   # Main notebook
├── turkey_earthquakes(1915-2021).csv              # Earthquake records
├── Heatmap of the Earthquakes Animated/           # Animated output files
└── README.md
```

## Key Insights
- Western and eastern Turkey are the most seismically active regions due to fault line proximity.
- Magnitude 4.0–5.5 earthquakes are most frequent; magnitude 7.0+ events are rare but devastating.
- The 1939 Erzincan and 1999 Izmit earthquakes stand out as catastrophic outliers.
- Earthquake frequency has increased in recent decades — partly attributable to improved detection.
- The animated heatmap reveals persistent seismic hotspots along the North Anatolian Fault.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and cleaning |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static maps and charts |
| Plotly | Interactive maps and animations |
| re | Text parsing for data cleaning |

## Data Sources
- `turkey_earthquakes(1915-2021).csv` — historical earthquake records in Turkey (date, time, latitude, longitude, depth, magnitude, location name).

## How to Use
1. Open `Turkey Earthquake Analysis (1915-2021).ipynb` in Jupyter Notebook.
2. Ensure the CSV file is in the same directory.
3. Run all cells to reproduce the analysis and generate the animated heatmap.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`.
