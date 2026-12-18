# Outdoor-Event-Decision-Play-No-Play-
An end-to-end Python and Google Colab machine learning project that cleans weather records and trains a `DecisionTreeClassifier` to predict whether to hold an outdoor event (`play_outdoor_event`: `Yes` / `No`).
## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Workflow & Methodology](#workflow--methodology)
- [Model Results](#model-results)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Future Improvements](#future-improvements)

## Project Overview
This notebook demonstrates a complete supervised classification workflow using decision trees. Rather than jumping directly into modeling, it emphasizes **data validation and preprocessing**—resolving duplicate entries, inconsistent text formatting, physically impossible sensor readings, and missing values before fitting the model.

## Dataset
- **Source File:** `antara_decision_tree.xlsx`
- **Raw Dimensions:** 2,000 rows × 6 columns
- **Post-Cleaning Dimensions:** 1,982 rows × 5 columns (after deduplication and dropping `day_id`)
- **Target Variable:** `play_outdoor_event` (binary: `0` = No, `1` = Yes)

| Feature | Type | Description |
| :--- | :--- | :--- |
| `outlook` | Categorical | Weather outlook (`Rainy`, `Sunny`, `Cloudy`) |
| `temperature_c` | Numeric | Temperature in degrees Celsius (°C) |
| `humidity_pct` | Numeric | Relative humidity percentage (%) |
| `wind_kmph` | Numeric | Wind speed in km/h |

## Workflow & Methodology
1. **Data Ingestion & Deduplication:** Loaded the Excel dataset, removed exact duplicate rows, and dropped the `day_id` identifier column to prevent data leakage.
2. **Validation & Outlier Checking:**
   - Standardized `outlook` text casing (`Rainy`, `Sunny`, `Cloudy`).
   - Replaced physically impossible values with nulls (`temperature_c < 0°C` or `> 55°C`; `humidity_pct < 0%` or `> 100%`).
   - Verified zero remaining IQR-based outliers across the numeric features.
3. **Imputation & Encoding:**
   - Imputed missing `temperature_c` and `humidity_pct` values using column means, and `outlook` using its mode.
   - Mapped `play_outdoor_event` to binary labels (`0`/`1`) and one-hot encoded `outlook`.
4. **Exploratory Data Analysis (EDA):**
   - Count plot comparing event decisions across weather outlooks.
   - Side-by-side histograms with KDE curves for temperature, humidity, and wind speed.
5. **Train/Test Split & Modeling:**
   - Stratified 80/20 split (**1,585 training** records / **397 test** records).
   - Trained `DecisionTreeClassifier(max_depth=5, random_state=42)` to balance predictive performance with interpretable decision rules.
6. **Evaluation & Interpretability:**
   - Generated a sample comparison table of actual vs. predicted outcomes.
   - Visualized performance with a confusion matrix heatmap.
   - Plotted the top three levels of the learned decision tree to inspect the primary splits.

## Model Results
Evaluated on the held-out test set of **397 records**:
- **Test Accuracy:** `97.73%` (`0.9773`)
- **Weighted F1 Summary:** `0.98` / `0.97`

## Repository Structure
```text
├── antara_decision_tree.xlsx      # Input weather dataset
├── decision_tree_notebook.ipynb   # Main Colab/Jupyter notebook
└── README.md                      # Project documentation

