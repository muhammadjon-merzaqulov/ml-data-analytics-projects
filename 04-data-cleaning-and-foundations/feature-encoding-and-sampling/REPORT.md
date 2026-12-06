# Feature Encoding, Statistical Sampling & k-NN Foundations — Analytical Report

**Notebooks Included:**
1. [`encoding.ipynb`](encoding.ipynb) — Categorical Feature Encoding Strategies
2. [`sampling.ipynb`](sampling.ipynb) — Sampling Designs & Confidence Intervals (Synthetic)
3. [`HW_sampling.ipynb`](HW_sampling.ipynb) — Population vs. Sample Representativeness (`97,297` rows)
4. [`knn.ipynb`](knn.ipynb) — k-NN Classification, Cross-Validation & `GridSearchCV` Tuning (`mid_term_data.csv`)

**Local Dataset Used:** [`../../datasets/mid_term_data.csv`](../../datasets/mid_term_data.csv) *(for `knn.ipynb`)*  

---

## 1. Executive Summary & Objective
This foundations module compiles four core data science building blocks: (1) preventing collinearity and ordinal distortion during **categorical encoding** (`encoding.ipynb`); (2) comparing **simple random, systematic, and stratified sampling** alongside $t$-distribution confidence intervals (`sampling.ipynb`); (3) auditing **sample representativeness** on a 97,297-patient diabetes and lifestyle population (`HW_sampling.ipynb`); and (4) optimizing **k-Nearest Neighbors (k-NN)** with 5-fold cross-validation and `GridSearchCV` on student placement data (`knn.ipynb`), improving CV accuracy to **94.72%** at `k = 11` and test F1-score to **80.50%** (vs. 68.18% for Logistic Regression in the companion Midterm notebook).

---

## 2. Dataset & Preprocessing
1. **`encoding.ipynb` (Synthetic E-Commerce Data, $n = 1,500$):**
   - Generated 1,500 rows × 7 columns (`City` [5 cities], `Gender` [2], `Product` [4], `Subscription` [`Free`, `Basic`, `Premium`], `Age` [18–70], `Income` [\$20k–\$150k], binary `Purchase`).
   - Applied `OneHotEncoder(drop="first", sparse_output=False)` on nominal variables (`City` → 4 dummy cols, `Gender` → 1, `Product` → 3) and `LabelEncoder` on `Subscription` (`Subscription_LE`), concatenating into a **1,500 × 12** encoded matrix.
2. **`sampling.ipynb` (Synthetic Statistical Simulations):**
   - Population pools of `N=22` (SRS `n=2`), `N=500` (systematic `k=10`), `N=300` (stratified `20 M + 20 F`), `N=1,000` uniform `[40,000, 60,000)` salary values (`n=100, 300, 500`), and `n=150` digital lifestyle data (`Age`, `Daily_Screen_Time`, exponential `Monthly_Spending` clipped `[100, 2000]`, `Satisfaction_Score`).
3. **`HW_sampling.ipynb` (`Diabetes_and_LifeStyle_Dataset .xlsx`, Colab external file):**
   - Full population: **97,297 rows × 31 columns** (24 numeric clinical/lifestyle metrics + 7 categorical demographics/outcomes).
   - Generated random samples without replacement (`np.random.seed(42)`) across executed sample sizes (`n=100` in Task 2–3, `n=500` in cell 23, and categorical comparison tables for `n=20,000` in cell 17 and `n=500` in cell 28).
4. **`knn.ipynb` (`../../datasets/mid_term_data.csv`):**
   - Cleaned 10,000 raw student records by dropping `College_ID`, removing **493** out-of-range rows (`CGPA`/`Prev_Sem_Result` outside `[5.0, 10.0]`, etc.) → 9,507 rows, removing **58** `IQ` IQR outliers (`[57.5, 141.5]`) → 9,449 rows, and dropping 36 nulls → **9,413 complete observations**.
   - Encoded `Internship_Experience` & `Placement` as `{No: 0, Yes: 1}`, dropped `Prev_Sem_Result` ($r = 0.979$ with `CGPA`), and standardized predictors with `StandardScaler`.

---

## 3. Models & Methodology
- **Encoding & Sampling (`encoding.ipynb`, `sampling.ipynb`, `HW_sampling.ipynb`):**
  - Evaluated Student's $t$-interval width $\bar{x} \pm t_{\alpha/2, n-1} \cdot \text{SEM}$ at 95% and 99% confidence levels (`scipy.stats.t.interval`).
  - Audited distribution fidelity via population vs. sample KDE/histograms (20 comparative subplots in `HW_sampling.ipynb`) and categorical proportion tables.
- **k-NN Classification & Hyperparameter Search (`knn.ipynb`):**
  - 80/20 split (`random_state=42`, 7,530 train / 1,883 test rows; test target balance: `1,571 No` / `312 Yes`).
  - Baseline `KNeighborsClassifier(n_neighbors=7)` evaluated on test set and via 5-fold `cross_val_predict` on all 9,413 rows.
  - Exhaustive F1 curve over $k \in [1, 24]$ and 5-fold `GridSearchCV` over `n_neighbors` $\in \{1, \dots, 24\}$.

---

## 4. Evaluation Results

### A. Confidence Interval Convergence (`sampling.ipynb`)
| Sample Size ($n$) | Mean | Std Dev | 95% CI Lower | 95% CI Upper | CI Width |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 100 (initial) | 50,316.88 | 5,452.06 | 49,229.62 | 51,404.14 | 2,174.51 |
| 100 (draw from `N=1,000`) | 50,522.07 | 5,431.29 | 49,438.96 | 51,605.18 | 2,166.23 |
| 300 (draw from `N=1,000`) | 49,903.28 | 5,883.34 | 49,233.70 | 50,572.85 | 1,339.15 |
| **500 (draw from `N=1,000`)** | **50,403.83** | **5,913.05** | **49,883.76** | **50,923.90** | **1,040.15** |

*Digital Lifestyle CI Study ($n=150$):* `Daily_Screen_Time` mean = **6.49 h** (95% CI `[5.90, 7.08]`, 99% CI `[5.71, 7.27]`); `Monthly_Spending` mean = **\$572.28** vs. median **\$390.28** (right-skewed).

### B. Population vs. Sample Representativeness (`HW_sampling.ipynb`, $N = 97,297$)
| Variable | Population Mean | Pop 95% CI | Sample Mean ($n=100$) | Sample 95% CI ($n=100$) | Sample Mean ($n=500$) | Sample 95% CI ($n=500$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `Age` | 50.19 | 50.10 – 50.29 | 49.26 | 46.23 – 52.29 | 50.08 | 48.78 – 51.39 |
| `bmi` | 25.62 | 25.59 – 25.64 | 25.33 | 24.70 – 25.97 | 25.31 | 25.00 – 25.63 |
| `glucose_fasting` | 111.12 | 111.04 – 111.21 | 111.62 | 108.88 – 114.36 | 110.75 | 109.58 – 111.92 |
| `glucose_postprandial` | 160.01 | 159.82 – 160.21 | 158.36 | 152.14 – 164.58 | 156.73 | 154.01 – 159.45 |
| `hba1c` | 6.52 | 6.52 – 6.53 | 6.48 | 6.32 – 6.64 | 6.44 | 6.37 – 6.51 |
| `triglycerides` | 121.47 | 121.19 – 121.74 | 128.81 | 121.02 – 136.60 | 119.41 | 115.65 – 123.17 |
| `hdl_cholesterol` | 54.04 | 53.98 – 54.11 | 54.93 | 53.27 – 56.59 | 55.16 | 54.31 – 56.02 |
| `ldl_cholesterol` | 103.00 | 102.79 – 103.21 | 99.69 | 93.21 – 106.17 | 100.97 | 97.97 – 103.97 |
| `diet_score` | 6.00 | 5.98 – 6.01 | 6.00 | 5.65 – 6.34 | 6.01 | 5.85 – 6.16 |
| `physical_activity_minutes_per_week` | 118.94 | 118.41 – 119.47 | 123.30 | — | 125.28 | 116.90 – 133.67 |

- *Categorical Fidelity:* In the `n=20,000` categorical audit (cell 17), `gender` (`50.23%` F / `47.75%` M / `2.02%` Other pop vs. `49.64%` / `48.40%` / `1.97%` sample) and `ethnicity` (`45.01%` White pop vs. `45.06%` sample) matched within `< 0.7 pp`.

### C. k-NN Classification & Hyperparameter Tuning (`knn.ipynb`, `mid_term_data.csv`)
| Evaluation Mode | Config | Accuracy | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Test Split ($n = 1,883$) | `KNeighborsClassifier(n_neighbors=7)` | 94.21% | **91.09%** | 72.12% | 80.50% |
| 5-Fold CV (`cross_val_predict`, $n = 9,413$) | `KNeighborsClassifier(n_neighbors=7)` | **95%** | 90% | **76%** | **82%** |
| 5-Fold `GridSearchCV` ($k \in [1, 24]$) | **Optimal `k = 11`** | **94.72%** | — | — | — |

- Test Confusion Matrix (`k=7`): `[[1549, 22], [87, 225]]` (macro F1 = `0.89`; 5-fold CV macro F1 = `0.90`).

---

## 5. Key Findings, Conclusion & Recommendations
- **k-NN Captures Non-Linear Placement Rules (`knn.ipynb`):** Compared to Logistic Regression on the identical cleaned dataset (`Midterm.ipynb`: 90.33% accuracy, 68.18% F1), k-NN improves test accuracy to **94.21%** and F1 to **80.50%** (and reaches **94.72% CV accuracy** at `k = 11`) because placement decisions depend on multi-feature threshold regions across `Communication_Skills`, `CGPA`, `IQ`, and `Projects_Completed`.
- **Sampling Precision Scales with $\sqrt{n}$ (`sampling.ipynb` & `HW_sampling.ipynb`):** Increasing sample size from 100 to 500 cuts the 95% confidence interval width by more than half (2,166 → 1,040), whereas `n=100` produces wide intervals that frequently drift outside the ultra-narrow 97,297-row population CIs (`Similar? = No` on 9/10 metrics at `n=100` and `n=500`, whereas `n=20,000` tracks population means tightly).
- **Encoding Watch-out (`encoding.ipynb`):** `LabelEncoder` assigns alphabetical codes (`Basic→0, Free→1, Premium→2`) rather than semantic order (`Free→0, Basic→1, Premium→2`); use `OrdinalEncoder(categories=[['Free', 'Basic', 'Premium']])` for true ordinal ranking.
- **Reproducibility Note (`HW_sampling.ipynb`):** Task 2–3 code cells were later re-run with `sample_size = 100` and `500` after the `20,000`-row sample categorical table and markdown conclusions were written; restore `sample_size = 20000` to reproduce the Task 4 `20,000`-row categorical output consistently.
