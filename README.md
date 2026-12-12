# Exploratory Data Analysis: What Drives Diamond Prices?

Exploratory data analysis of the **Diamonds** dataset (`53,940` diamonds, `10` variables) investigating data quality, distributions, the "4 Cs" (Carat, Cut, Color, Clarity), confounding by carat weight, statistical significance, and feature importance for predicting price.

## Files
- `EDA_Project_Diamonds.ipynb` — Full Jupyter notebook with data cleaning, visualizations, statistical tests, and Random Forest feature-importance modeling.
- `EDA_Project_Diamonds.html` — Rendered HTML report exported from the executed notebook.
- `diamonds.csv` — Local copy of the diamonds dataset (`seaborn-data`).
- `requirements.txt` — Python dependencies required to run the notebook.

## Setup & Run
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook EDA_Project_Diamonds.ipynb
```

## Key Findings
- **Data Cleaning:** Removed `183` invalid/duplicate rows (`0.34%`), leaving `53,757` diamonds.
- **Carat Dominates Price:** Pearson correlation `r ≈ 0.92` (`log–log r = 0.966`, Spearman `rho = 0.963`).
- **Confounding by Carat:** Raw grade averages appear inverted (e.g., *Ideal* cut cheaper than *Fair*) because lower grades tend to be heavier stones; controlling for carat (`0.9–1.1 ct`) restores the expected ordering (Kruskal–Wallis across clarity: `H = 4766.6`).
- **Modeling:** A `RandomForestRegressor` on `log(price)` achieves `R² = 0.991` on the held-out test split, with size variables carrying ~95% of grouped feature importance.
