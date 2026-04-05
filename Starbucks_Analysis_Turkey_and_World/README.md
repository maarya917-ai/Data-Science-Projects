# Starbucks Analysis — Turkey & World

## Project Overview
A geographical and operational analysis of **Starbucks store locations worldwide**, with a deep dive into the Turkish market. The project explores store distribution by country, city, ownership type, and brand across Starbucks' global directory.

## Folder Structure
```
Starbucks_Analysis_Turkey_and_World/
├── Untitled.ipynb   # Main notebook
├── Data/
│   └── directory.csv   # Starbucks global store directory
└── README.md
```

## Key Insights
- Shanghai has the highest number of Starbucks stores of any city in the world.
- California has the most Starbucks locations of any US state.
- Company-owned stores dominate globally, with Licensed and Franchise formats in specific regions.
- In Turkey, **all stores are Starbucks-branded** (no Teavana or other sub-brands).
- Istanbul leads Turkey with 160+ stores — reflecting its population density.
- Three timezone designations are used for Istanbul stores due to historical timezone changes.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and grouping |
| NumPy | Numerical operations |
| Matplotlib | Bar charts and maps |
| Seaborn | Statistical plots |
| mpl_toolkits | Map projections |

## Data Sources
- `Data/directory.csv` — Starbucks global store directory with brand, ownership type, city, state/province, country, postcode, phone, and coordinates.

## How to Use
1. Open `Untitled.ipynb` in Jupyter Notebook.
2. Ensure `Data/directory.csv` is in place.
3. Run all cells to reproduce the global and Turkey-specific analysis.
4. Requires: `pandas`, `numpy`, `matplotlib`, `seaborn`, `mpl_toolkits`.
