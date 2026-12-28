# Book Rating Prediction — DSTI MSc Python Machine Learning Lab

> Group coursework project for the **Applied MSc in Data Science & AI** at **Data ScienceTech Institute (DSTI)**: exploratory data analysis and baseline regression modeling on book metadata (`books.csv`).

> **Note:** This repository preserves the original DSTI Python Machine Learning Labs notebook and report (`PythonLabsGroupProject.ipynb`, `Python_labs_report.pdf`). It uses **Scikit-learn** baseline regressors (**Linear Regression** and **Random Forest Regression**). It does **not** include the separate LightGBM / CatBoost / Optuna RecSys ranking pipeline referenced on the portfolio.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `PythonLabsGroupProject.ipynb` | Main Jupyter notebook: data cleaning, EDA, feature encoding, Linear Regression, and Random Forest Regression |
| `Environment.ipynb` | Original notebook recording package installation steps (`numpy`, `pandas`, `seaborn`, `scikit-learn`) |
| `Python_labs_report.pdf` | 3-page DSTI group lab report summarizing methodology and metrics |
| `requirements.txt` | Python dependencies required to run the notebook |

---

## Dataset Overview

* **Input file:** `data/books.csv` (not bundled in this repository; place locally under `data/` before running)
* **Loaded shape:** `11,123` rows × `12` columns (after skipping 4 malformed CSV lines)
* **Columns:** `bookID`, `title`, `authors`, `average_rating`, `isbn`, `isbn13`, `language_code`, `num_pages`, `ratings_count`, `text_reviews_count`, `publication_date`, `publisher`
* **Note on pandas version:** The original notebook was executed with pandas `1.5.x` (`error_bad_lines=False`). On pandas `2.x+`, replace with `on_bad_lines="skip"`.

---

## Workflow

1. **Data Cleaning:** Stripped leading whitespace from `num_pages`, parsed `publication_date`, imputed two missing publication dates, normalized `language_code` casing, removed extreme page-count outliers (`> 3,000` pages), and merged duplicate book titles.
2. **Exploratory Data Analysis:** Distribution plots, box plots, scatter plots, and correlation heatmaps using `matplotlib` and `seaborn`.
3. **Feature Encoding & Split:** Encoded `language_code` with `OrdinalEncoder` and split features for train/test regression evaluation.
4. **Baseline Modeling (`scikit-learn`):**
   * `LinearRegression`
   * `RandomForestRegressor(n_estimators=1000)`

*(Note: `Ridge`, `cross_val_score`, `GridSearchCV`, and `RandomizedSearchCV` are imported in cell 1 of the notebook, while the executed training/evaluation cells benchmark `LinearRegression` and `RandomForestRegressor`.)*

---

## Recorded Notebook Results

Values below match the executed outputs in `PythonLabsGroupProject.ipynb` (cells 30 & 33) and `Python_labs_report.pdf`:

| Model | Split | MSE | R² | MAE | RMSE |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **Linear Regression** | Train | `0.126` | `0.016` | `0.231` | `0.355` |
| **Linear Regression** | Test | `0.099` | `0.003` | `0.225` | `0.314` |
| **Random Forest (`n_estimators=1000`)** | Train | `0.014` | `0.888` | `0.079` | `0.120` |
| **Random Forest (`n_estimators=1000`)** | Test | `0.102` | `-0.035` | `0.213` | `0.320` |

**Takeaway:** The unregularized Random Forest overfits the training split strongly (`R² = 0.888` train vs. `-0.035` test), and metadata features alone have limited linear explanatory power for `average_rating` without user-level interactions or stronger regularization.

---

## Usage

```bash
pip install -r requirements.txt
mkdir -p data
# Place books.csv at data/books.csv
jupyter notebook PythonLabsGroupProject.ipynb
```

---

## License

MIT License — see [LICENSE](LICENSE).
