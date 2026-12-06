# Employee Salary Modeling — Analytical Report

**Notebook:** [`knn_vs_linear_regression.ipynb`](knn_vs_linear_regression.ipynb)  
**Dataset:** [`../../datasets/employee_data.csv`](../../datasets/employee_data.csv)  

---

## 1. Executive Summary & Objective
Accurate compensation benchmarking helps HR teams establish equitable pay bands across roles and tenure levels. This project compares parametric linear models (**Multiple Linear Regression**, **Degree-2 Polynomial Regression**) against non-parametric **k-Nearest Neighbors Regression** ($k \in \{3, 5, 7\}$) to predict employee `Salary` from `Gender`, `Experience (Years)`, and 11 IT job `Position` categories. **Polynomial Regression (degree = 2)** achieved the strongest performance with **$R^2$ = 64.33%**, **MAE = \$20,709.05**, and **MSE = 580,988,339.66**.

---

## 2. Dataset & Preprocessing
- **Raw Dataset:** 400 rows × 5 columns (`ID`, `Gender`, `Experience (Years)`, `Position`, `Salary`), 0 missing values, 0 duplicates. `ID` was dropped before modeling.
- **Summary Statistics (Raw, $n = 400$):** `Experience (Years)` ranged from 0 to 20 years (mean 9.67, std 6.10); `Salary` ranged from \$43,643 to \$269,950 (mean \$131,701.20, median \$128,561.50, std \$43,351.51).
- **Outlier Filtering:** IQR screening (`Salary` bounds `[\$14,609.38, \$243,610.38]`) removed **5 high-salary outliers**, leaving **395 rows** (`Experience (Years)` had 0 outliers).
- **Categorical Balance & Encoding:**
  - `Gender`: balanced (**198 Male**, **197 Female**), label-encoded as `{'M': 0, 'F': 1}`.
  - `Position`: 11 well-balanced roles (29–43 records each, e.g., Web Developer: 43, IT Security Analyst: 39, Cloud Solutions Architect: 29), dummy-encoded (`pd.get_dummies(..., drop_first=True)`).
- **Scaling:** All predictors were standardized with `StandardScaler` prior to splitting. No severe multicollinearity was observed among predictors.

---

## 3. Models & Methodology
- **Train/Test Split:** 80% training (316 rows) / 20% testing (79 rows) with `random_state=42`.
- **Models Evaluated:**
  1. `LinearRegression` (baseline linear model)
  2. `PolynomialFeatures(degree=2, include_bias=False)` + `LinearRegression`
  3. `KNeighborsRegressor` with `n_neighbors` $\in \{3, 5, 7\}$
- **Metrics:** Mean Absolute Error (MAE), Mean Squared Error (MSE), and Coefficient of Determination ($R^2$).

---

## 4. Evaluation Results

| Model | Configuration | MAE (\$) | MSE | $R^2$ (%) |
| :--- | :--- | :---: | :---: | :---: |
| **Polynomial Regression** | `degree=2, include_bias=False` | **20,709.05** | **580,988,339.66** | **64.33%** |
| **Linear Regression** | Default OLS | 21,568.18 | 607,522,900.47 | 62.70% |
| **k-NN Regressor (`k=7`)** | `n_neighbors=7` | 23,671.27 | *See note* | 51.45% |
| **k-NN Regressor (`k=5`)** | `n_neighbors=5` | 24,060.03 | 838,657,973.35 | 48.51% |
| **k-NN Regressor (`k=3`)** | `n_neighbors=3` | 25,131.05 | 902,176,199.19 | 44.61% |

*Note on `k=7` MSE:* In notebook cell 67, the print call accidentally referenced `mse_knn3` instead of `mse_knn7`, printing `902,176,199.19`; `R2 7` (`51.45%`) and `MAE 7` (`23,671.27`) confirm `k=7` improved over `k=5` in both MAE and $R^2$.

---

## 5. Key Findings, Conclusion & Recommendations
- **Model Comparison:** Parametric models outperform k-NN by over 11–13 percentage points in $R^2$ (62.70%–64.33% vs. 44.61%–51.45%). Degree-2 Polynomial Regression delivers the lowest MAE (\$20,709.05) and highest $R^2$ (64.33%) because interaction terms capture position-specific experience premiums (e.g., experience scaling differently for IT Managers vs. IT Support Specialists).
- **k-NN Limitation:** With 12 predictors (including 10 sparse dummy columns for `Position`) and only 316 training points, k-NN suffers from neighborhood sparsity; increasing $k$ from 3 to 7 smooths variance ($R^2$ rises from 44.61% to 51.45%) but cannot match regression hyperplanes.
- **Recommendations:**
  1. Fix the `mse_knn7` print typo in cell 67 and apply `Ridge` or `Lasso` regularization to the degree-2 polynomial expansion (which generates 90 interaction terms from 12 features on 316 training rows) to guard against overfitting.
  2. Test tree-based ensembles (`RandomForestRegressor`, `GradientBoostingRegressor`) to capture role × experience non-linearities without blowing up feature dimensionality.
