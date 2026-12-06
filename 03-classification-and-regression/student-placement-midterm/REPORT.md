# Student Placement Midterm — Analytical Report

**Notebook:** [`Midterm.ipynb`](Midterm.ipynb)  
**Dataset:** [`../../datasets/mid_term_data.csv`](../../datasets/mid_term_data.csv)  

---

## 1. Executive Summary & Objective
Campus recruitment teams and university career offices need reliable indicators of student job placement readiness. This midterm project combines **Logistic Regression** (predicting binary `Placement`) with **Multiple Linear Regression** (testing predictability of `Academic_Performance`) across 10,000 student profiles. After strict domain-range validation, IQR outlier filtering, and multicollinearity removal, Logistic Regression achieves **90.33% accuracy**, **75.00% precision**, **62.50% recall**, and a **68.18% F1-score** on the 1,883-student test split.

---

## 2. Dataset & Preprocessing
- **Raw Dataset:** 10,000 rows × 10 columns (`College_ID` dropped → 9 modeling columns). `Prev_Sem_Result` contained 19 missing values (9,981 non-null) and `CGPA` contained 20 missing values (9,980 non-null).
- **Domain-Range Validation:** Flagged and removed **493 rows** violating expected bounds (`Prev_Sem_Result` and `CGPA` outside `[5.0, 10.0]`—including raw CGPA values up to `10.46` and down to `4.54`—`Academic_Performance` outside `[1, 10]`, `Extra_Curricular_Score` outside `[0, 10]`, `Communication_Skills` outside `[1, 10]`, `Projects_Completed` outside `[0, 5]`), reducing rows from **10,000 to 9,507**.
- **Outliers, Duplicates & Nulls:**
  - IQR screening flagged **58** `IQ` outliers outside `[57.50, 141.50]` (0 outliers in all other columns) → **9,449 rows**.
  - 0 duplicate rows found.
  - `df.dropna()` removed 36 remaining rows with `NaN` in `CGPA`/`Prev_Sem_Result` → **9,413 complete observations**.
- **Target Imbalance & Encoding:** Prior to `dropna()`, `Placement` was imbalanced with **7,897 `No` (83.57%)** vs. **1,552 `Yes` (16.43%)**, while `Internship_Experience` was `5,704 No / 3,745 Yes`. Both binary text columns were mapped via `{'No': 0, 'Yes': 1}`.
- **Multicollinearity Mitigation:** `CGPA` and `Prev_Sem_Result` showed extreme correlation (**r = 0.9789**); `Prev_Sem_Result` was dropped before building the predictive Logistic Regression model.

---

## 3. Models & Methodology
- **Statistical Inference (`statsmodels.Logit`):** Fit on all 9,413 complete rows (8 predictors + constant).
- **Placement Classification:** `StandardScaler` fit on `X_train` and applied to `X_test`, 80/20 split (`random_state=42`, 1,883 test rows), `LogisticRegression(random_state=42)` excluding `Prev_Sem_Result`.
- **Academic Performance Regression:** 80/20 split (`random_state=42`) using `LinearRegression` to predict `Academic_Performance` from the remaining 8 columns.

---

## 4. Evaluation Results

### Classification (`Placement`, Test Set $n = 1,883$)
| Model | Accuracy | Precision | Recall | F1-Score | Confusion Matrix (`[[TN, FP], [FN, TP]]`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** (`StandardScaler`) | **90.33%** | **75.00%** | **62.50%** | **68.18%** | `[[1506, 65], [117, 195]]` |

### Statistical Logit & Linear Regression Benchmarks
| Model | Target | Key Metrics / Significance |
| :--- | :--- | :--- |
| `statsmodels.Logit` ($n = 9,413$) | `Placement` | Pseudo $R^2$ = **0.5150**, Log-Likelihood = **-2,043.2**, LLR $p = 0.000$ |
| `LinearRegression` (Test $n = 1,883$) | `Academic_Performance` | **$R^2$ = 0.00**, MAE = **2.49**, MSE = **8.20** |

**Top Standardized Logistic Regression Coefficients (8-feature model):**
- `Communication_Skills`: **+1.830** ($p = 0.000$ in Logit)
- `CGPA`: **+1.698** ($p = 0.000$ in Logit)
- `IQ`: **+1.624** ($p = 0.000$ in Logit)
- `Projects_Completed`: **+1.164** ($p = 0.000$ in Logit)
- `Academic_Performance` ($p = 0.599$), `Internship_Experience` ($p = 0.897$), and `Extra_Curricular_Score` ($p = 0.241$) were statistically insignificant.

---

## 5. Key Findings, Conclusion & Recommendations
- **Core Placement Drivers:** Campus placement is overwhelmingly driven by four measurable pillars: `Communication_Skills`, `CGPA`, `IQ`, and `Projects_Completed`. Surprisingly, `Internship_Experience` ($r = -0.011$ with `Placement`) and `Extra_Curricular_Score` ($r = -0.008$) showed virtually zero predictive power in this dataset.
- **Why `Academic_Performance` Yielded $R^2 = 0.00$:** `Academic_Performance` exhibits near-zero correlation ($|r| \le 0.027$) with every other variable in the dataset, behaving like independent uniform noise (range 1–10, mean 5.55, std 2.87).
- **Recommendations:**
  1. Benchmark non-linear classifiers such as k-NN (evaluated in the companion [`knn.ipynb`](../../04-data-cleaning-and-foundations/feature-encoding-and-sampling/knn.ipynb) notebook, which lifts accuracy to **94.72% CV** and F1 to **80.50%**) or tree ensembles to capture placement eligibility cutoffs (e.g., minimum CGPA + IQ thresholds).
  2. Apply `class_weight='balanced'` or threshold optimization to reduce the 117 false negatives (`FN = 117` out of 312 placed test students).
