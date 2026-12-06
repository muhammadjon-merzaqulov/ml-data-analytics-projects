# King County House Prices & Regression Benchmarks — Analytical Report

**Notebooks:** [`ky_king.ipynb`](ky_king.ipynb) (Primary) & [`linear_regression.ipynb`](linear_regression.ipynb) (Regression Foundations)  
**Primary Dataset:** [`../../datasets/house_price.xlsx`](../../datasets/house_price.xlsx)  

---

## 1. Executive Summary & Objective
This module combines a full-scale residential property valuation pipeline for **King County, Washington** (`ky_king.ipynb`) with three foundational regression benchmarks (`linear_regression.ipynb` covering marketing ROI on `Advertising.xlsx` and study-hour score modeling). In King County home valuation across 20,451 cleaned properties, **Degree-2 Polynomial Regression** achieved the strongest held-out performance with **$R^2$ = 0.6059** and **MAE = \$102,740.13**, improving substantially over Multiple Linear Regression ($R^2$ = 0.5916) and Simple Linear Regression on `sqft_living` ($R^2$ = 0.3958).

---

## 2. Dataset & Preprocessing

### A. King County Housing (`house_price.xlsx` — sheet `kc_house_data`)
- **Raw Dataset:** **21,613 rows × 17 columns** (`id`, `date`, `price`, `bedrooms`, `bathrooms`, `sqft_living`, `sqft_lot`, `floors`, `waterfront`, `view`, `condition`, `grade`, `sqft_above`, `sqft_basement`, `yr_built`, `yr_renovated`, `zipcode`), with **0 missing values**. Raw mean price = **\$540,088.14** (range \$75,000–\$7,700,000).
- **Date & Feature Engineering:** Converted `date` to sale year (`2014` / `2015`) and engineered binary indicator `has_basement` (`'Yes'` if `sqft_basement > 0` else `'No'`).
- **Outlier & Anomaly Removal:**
  - Applied IQR bounds on `price` ($Q_1 = \$321,950$, $Q_3 = \$645,000$, upper bound $= \$1,129,575$), removing 1,146 luxury price outliers (**21,613 → 20,467 rows**).
  - Removed 16 unrealistic structural records (`bedrooms == 0`, `bedrooms == 33`, or `bathrooms == 0`), leaving **20,451 cleaned transactions**.
- **Correlations:** `sqft_living` showed a strong positive correlation with `price` (**r = 0.6222**), compared to `sqft_lot` ($r = 0.0944$).

### B. Regression Foundations (`linear_regression.ipynb`)
- **`Advertising.xlsx` (Colab external file):** 200 rows × 4 cols (`TV`, `radio`, `newspaper`, `sales`). Removed 2 `newspaper` IQR outliers (> 93.625) → **198 rows**.
- **`Test.xlsx` (Colab external file):** 25 rows × 2 cols (`Hours`, `Scores`), 0 outliers, Pearson $r = 0.9762$.
- **Inline CSV (`StringIO`):** 10 rows × 2 cols (`Hours`, `Scores`), 0 nulls, 0 duplicates, 0 outliers, Pearson $r = 0.9872$.

---

## 3. Models & Methodology
- **King County (`ky_king.ipynb`, 85/15 split, `random_state=1`):**
  1. **Simple Linear Regression (SLR):** `sqft_living` → `price`.
  2. **Multiple Linear Regression (MLR):** All features excluding `id` and `date` (with `has_basement` dummy-encoded).
  3. **Polynomial Regression (`deg=2`):** `PolynomialFeatures(degree=2, include_bias=False)` + `LinearRegression`.
  - *(Cells 50–55 also stage exploratory feature-subset OLS checks and a `Ridge(alpha=0.1)` pipeline whose outputs were not executed in the saved notebook.)*
- **Companion Benchmarks (`linear_regression.ipynb`, 80/20 split, `random_state=42`):**
  - Multiple Linear Regression on Advertising (`TV`, `radio`, `newspaper` → `sales`).
  - Simple Linear Regression on `Test.xlsx` and inline `Hours` → `Scores`.

---

## 4. Evaluation Results

### King County House Price Valuation (`ky_king.ipynb`, 15% Test Split)
| Model | Feature Set | $R^2$ | MAE (\$) |
| :--- | :--- | :---: | :---: |
| **Polynomial Regression (`deg=2`)** | All cleaned features + `has_basement` | **0.6059** | **102,740.13** |
| Multiple Linear Regression | All cleaned features + `has_basement` | 0.5916 | 105,202.59 |
| Simple Linear Regression | `sqft_living` only | 0.3958 | 131,906.72 |

### Companion Regression Benchmarks (`linear_regression.ipynb`, 20% Test Split)
| Benchmark | Dataset | $R^2$ | MAE | MSE | Key Coefficients |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Advertising MLR | `Advertising.xlsx` ($n=198$) | **0.90** | 1.25 | 2.74 | `TV`: +0.0452, `radio`: +0.1824, `newspaper`: +0.0050 |
| Student Hours SLR (`Test.xlsx`) | `Test.xlsx` ($n=25$) | — | — | — | Intercept: 2.8269, `Hours`: +9.6821 |
| Student Hours SLR (Inline CSV) | 10-row `StringIO` | **0.9786** | 2.22 | 6.18 | Intercept: 0.9880, `Hours`: +9.2376 (9.25h → **86.44**) |

---

## 5. Key Findings, Conclusion & Recommendations
- **Value of Multi-Feature & Non-Linear Modeling:** Expanding from `sqft_living` alone ($R^2 = 0.3958$) to full property attributes (`grade`, `zipcode`, `waterfront`, `view`, `yr_built`, `bathrooms`) boosts explained price variance by nearly **+20 percentage points** ($R^2 = 0.5916$), and degree-2 polynomial interactions push $R^2$ to **0.6059** while cutting MAE by **\$29,166.59** vs. SLR.
- **Channel Attribution Insight (`Advertising`):** `radio` (+0.1824 per unit spend) and `TV` (+0.0452) drive sales strongly, whereas `newspaper` (+0.0050) has negligible marginal return.
- **Recommendations for King County:**
  1. Treat `zipcode` as categorical (one-hot or target-encoded) rather than a continuous integer, as postal codes do not scale linearly with neighborhood wealth.
  2. Standardize features and complete execution of regularized `Ridge` / `Lasso` and tree ensembles (`XGBoost` / `LightGBM`), which typically exceed $R^2 > 0.85$ on King County housing data.
