# Age, Gender & Ethnicity Prediction with Python

## Project Overview
A deep learning project that predicts the **age**, **gender**, and **ethnicity** of individuals from facial images using Convolutional Neural Networks (CNNs) built with TensorFlow and Keras. The model is trained on the UTK Face dataset from Kaggle and includes visual exploration of demographic distributions.

## Folder Structure
```
Age_Gender_Ethnicity_Prediction_with_Python/
├── Age, Gender & Ethnicity Prediction.ipynb   # Main notebook
└── README.md
```

## Key Insights
- The dataset contains pixel-level image data with labeled age, gender, and ethnicity attributes.
- Age distribution shows a wide spread; gender is binary (Male/Female) with slight imbalance.
- A binary classification CNN was built for gender prediction, achieving strong validation performance.
- Training was stopped early using a custom callback once `val_loss` dropped below 0.27.
- Plotly bar charts reveal clear demographic distributions across the dataset.

## Tools Used
| Library | Purpose |
|---------|---------|
| TensorFlow / Keras | CNN model building and training |
| NumPy | Numerical operations |
| Pandas | Data manipulation |
| Matplotlib | Static visualizations |
| Plotly | Interactive charts |
| scikit-learn | Train/test split |

## Data Sources
- **Kaggle**: [Age, Gender & Ethnicity Dataset](https://www.kaggle.com/code/shahraizanwar/age-gender-ethnicity-prediction/data) — 48×48 pixel grayscale face images with age, gender, and ethnicity labels.

## How to Use
1. Download the dataset from the Kaggle link above.
2. Open `Age, Gender & Ethnicity Prediction.ipynb` in Jupyter Notebook or JupyterLab.
3. Run all cells sequentially. The notebook handles data loading, EDA, model training, and evaluation.
4. Requires: `tensorflow`, `pandas`, `numpy`, `matplotlib`, `plotly`, `scikit-learn`.
