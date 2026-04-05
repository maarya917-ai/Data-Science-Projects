# Fake News Detection with Python

## Project Overview
An NLP and machine learning project that classifies news articles as **real or fake** using text features. Four classification algorithms are trained and compared, with a manual testing interface for custom inputs.

## Folder Structure
```
Fake News Detection in Python/
├── Fake News Detection.ipynb   # Main notebook
├── Dataset Fake News/
│   ├── Fake.csv                # Fake news articles
│   ├── True.csv                # Real news articles
│   └── manual_testing.csv      # Sample for manual testing
└── README.md
```

## Key Insights
- Text preprocessing (removing punctuation, lowercasing, stopword removal) significantly improves model performance.
- Logistic Regression and Gradient Boosting achieve high accuracy on this binary classification task.
- Random Forest and Decision Tree are also evaluated as baseline comparisons.
- The model generalizes well to manually entered headlines in the testing section.
- TF-IDF vectorization of article text is the primary feature engineering step.

## Tools Used
| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| scikit-learn | TF-IDF, classifiers, evaluation |
| re / string | Text cleaning and preprocessing |

## Data Sources
- `Dataset Fake News/Fake.csv` — collection of fake news articles.
- `Dataset Fake News/True.csv` — collection of verified real news articles.
- `Dataset Fake News/manual_testing.csv` — sample articles for live testing.

## How to Use
1. Open `Fake News Detection.ipynb` in Jupyter Notebook.
2. Ensure all three CSV files are in the `Dataset Fake News/` folder.
3. Run all cells — the notebook trains four models and provides a manual testing cell.
4. Enter a custom news headline in the manual testing section to get a prediction.
5. Requires: `pandas`, `numpy`, `scikit-learn`.
