# AI Job Market Analysis — Analytical Report

**Notebook:** [`hire_data.ipynb`](hire_data.ipynb)  
**Dataset:** [`../../datasets/ai_job_dataset.csv`](../../datasets/ai_job_dataset.csv)  

---

## 1. Executive Summary & Objective
Global AI compensation varies widely by seniority, employer scale, geography, and specialized technical skills. This project builds an end-to-end compensation modeling pipeline across 15,000 international AI job postings to quantify salary drivers (`statsmodels.OLS`) and predict annual compensation in USD (`salary_usd`). Comparing Linear Regression against Degree-2 Polynomial Regression across 36 engineered features, **Degree-2 Polynomial Regression** delivers the best accuracy with **$R^2$ = 68.72%**, **MAE = \$22,927.33**, and **MSE = 893,098,946.26**.

---

## 2. Dataset & Preprocessing
- **Raw Dataset:** 15,000 rows × 19 columns with **0 missing values** and **0 duplicate rows**.
- **Currency Normalization:** Converted `salary_usd` using explicit FX multipliers (`USD`: 1.0 [11,957 rows], `EUR`: 1.17 [2,314 rows], `GBP`: 1.34 [729 rows]), raising mean salary to **\$120,646.90** (range \$32,519.00–\$416,029.80), then dropped `salary_currency`.
- **Outlier Removal:** IQR screening on `salary_usd` (upper bound = **\$273,656.90**) removed **526 executive-outlier postings**, leaving **14,474 rows** (`years_experience` and `benefits_score` had 0 outliers).
- **Feature Selection & Engineering (18 → 38 columns):**
  - Dropped 8 non-target/administrative columns (`job_id`, `employee_residence`, `remote_ratio`, `industry`, `posting_date`, `application_deadline`, `job_description_length`, `company_name`).
  - **Ordinal Encodings:** `company_size` (`S`: 1 [4,940], `M`: 2 [4,824], `L`: 3 [4,710]); `experience_level` (`EN`: 1 [3,718], `MI`: 2 [3,781], `SE`: 3 [3,741], `EX`: 4 [3,234]); `employment_type` (`PT`: 1, `CT`: 2, `FL`: 3, `FT`: 4); `education` (`Associate`: 1 through `PhD`: 4).
  - **Skill Extraction:** Exploded and multi-hot encoded **24 technical skills** via `str.get_dummies(sep=', ')` (top skills: `Python` 4,294, `SQL` 3,290, `TensorFlow` 2,922, `Kubernetes` 2,903, `Scala` 2,692, `PyTorch` 2,669).
  - **Regional Grouping:** Mapped 20 `company_location` countries into 4 macro-regions (`Europe`, `North America`, `Asia`, `Oceania`) and dummy-encoded (`drop_first=True`, baseline = `Asia`).
  - **Role Tracks:** Mapped 20 `job_title` classes (mean salaries from **\$116,727** for Machine Learning Engineer to **\$109,514** for Machine Learning Researcher) into 4 role-track columns (`job_ai`, `job_ml`, `job_data`, `job_applied_ai`).
- **Multicollinearity Mitigation & Scaling:** Dropped `years_experience` prior to predictive modeling due to overlap with `experience_level`, then standardized all 36 features with `StandardScaler`.

---

## 3. Models & Methodology
- **Econometric Inference (`statsmodels.OLS`):** Fit on all 14,474 rows (37 predictors including `years_experience`) to measure partial dollar effects and statistical significance ($t$-stats, $p$-values).
- **Predictive Modeling:** 80/20 train/test split (`random_state=42`, 11,579 train / 2,895 test rows), evaluating:
  1. `LinearRegression` (baseline OLS on 36 scaled features)
  2. `PolynomialFeatures(degree=2, include_bias=False)` + `LinearRegression`

---

## 4. Evaluation Results

### Predictive Performance (Test Set, $n = 2,895$)
| Model | Feature Space | MAE (\$) | MSE | $R^2$ (%) |
| :--- | :--- | :---: | :---: | :---: |
| **Polynomial Regression (`deg=2`)** | 36 features → degree-2 expansion | **22,927.33** | **893,098,946.26** | **68.72%** |
| **Linear Regression** | 36 scaled features | 23,292.89 | 908,257,764.42 | 68.19% |

### Statistical OLS Drivers ($n = 14,474$, $R^2 = 0.680$, Adj. $R^2 = 0.679$, $F = 828.0$)
- **Strongest Positive Drivers:** `experience_level` (**+\$28,970/tier**, $t = 47.585, p < 0.001$), `company_size` (**+\$11,700/tier**, $t = 37.685, p < 0.001$), macro-regions (`region_Europe` $p = 0$, `region_North America` $p = 1.83 \times 10^{-266}$, `region_Oceania` $p = 5.70 \times 10^{-95}$ vs. Asia), and `years_experience` (**+\$1,822/yr**, $t = 14.680, p < 0.001$).
- **Statistically Weak / Non-Significant:** Most individual skills (`Python` $p = 0.606$, `PyTorch` $p = 0.910$), `education` ($p = 0.592$), and `employment_type` ($p = 0.403$) showed minimal independent linear impact once seniority, firm size, and region were controlled (only `Tableau` $p = 0.008$, `AWS` $p = 0.012$, and `TensorFlow` $p = 0.035$ fell below $p < 0.05$).

---

## 5. Key Findings, Conclusion & Recommendations
- **Macro Factors Dominate Compensation:** Experience tier (`EN → EX`), employer scale (`S → L`), and regional labor markets explain nearly 68% of AI salary variance, whereas specific programming frameworks or degree levels contribute marginally in isolation.
- **Diminishing Returns of Polynomial Expansion:** Expanding 36 features to degree-2 adds only **+0.53 pp** in $R^2$ (68.72% vs. 68.19%) while creating hundreds of redundant binary-interaction columns.
- **Recommendations:**
  1. Replace arbitrary ordinal mappings on nominal `job_title` tracks (`1..7`) and `employment_type` (`PT/CT/FL/FT`) with one-hot encoding so linear coefficients do not assume artificial spacing across roles or contract types.
  2. Retain `company_location` country fixed effects (e.g., Switzerland vs. India/China vary dramatically even within macro-regions) and test gradient-boosted trees (`LightGBM` / `XGBoost`) to capture country × seniority pay bands.
