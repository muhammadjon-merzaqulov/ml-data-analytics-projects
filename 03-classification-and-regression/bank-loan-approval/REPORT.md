# Bank Loan Approval Prediction — Analytical Report

**Notebook:** [`Logistic_Bankloan.ipynb`](Logistic_Bankloan.ipynb)  
**Dataset:** [`../../datasets/bankloan.csv`](../../datasets/bankloan.csv)  

---

## 1. Executive Summary & Objective
Personal loan campaigns are a core revenue driver for retail banks, yet the vast majority of contacted customers decline offers. This project builds an interpretable **Logistic Regression** classifier to predict whether a bank customer will accept a personal loan offer (`Personal.Loan`), combining statistical inference (`statsmodels.Logit`) with predictive evaluation (`scikit-learn`). After data cleaning and multicollinearity mitigation, the model achieves **96.90% accuracy**, **77.50% precision**, **63.27% recall**, and a **69.66% F1-score** on the 871-sample test set.

---

## 2. Dataset & Preprocessing
- **Raw Dataset:** 5,000 rows × 14 columns (`ID` dropped → 13 features/target), 0 missing values, and 0 duplicate records.
- **Data Quality & Outlier Removal:**
  - `Experience` contained invalid negative values (`min = -3`). Lower-bound clamping (`max(0, Q1 - 1.5 * IQR)`) flagged 52 rows.
  - IQR screening on continuous predictors identified **52** outliers in `Experience`, **96** in `Income` (> 186.50), **324** in `CCAvg` (> 5.20), and **291** in `Mortgage` (> 252.50); `Age` and `Family` had 0 outliers.
  - Dropping the deduplicated outlier indices reduced the dataset from **5,000 to 4,353 rows**.
- **Class Balance:**
  - `Personal.Loan`: **4,080** non-acceptors (93.73%) vs. **273** acceptors (6.27%) — strongly imbalanced.
  - Secondary predictors: `CD.Account` (`4,146` No / `207` Yes), `Securities.Account` (`3,898` No / `455` Yes), `CreditCard` (`3,065` No / `1,288` Yes), `Online` (`2,586` Yes / `1,767` No), and `Education` (`1`: 1,707, `2`: 1,285, `3`: 1,361).
- **Multicollinearity Mitigation:** Correlation analysis revealed near-perfect collinearity between `Age` and `Experience` (**r = 0.994**), alongside moderate correlation between `Income` and `CCAvg` ($r = 0.519$). `Experience` was dropped before final model training (retaining 11 features).
- **Scaling:** `StandardScaler` fit on `X_train` and applied to `X_test`.

---

## 3. Models & Methodology
- **Statistical Inference (`statsmodels.Logit`):** Fit via Maximum Likelihood Estimation on all 4,353 cleaned rows (12 predictors + constant) to inspect $z$-statistics and $p$-values.
- **Predictive Modeling (`sklearn.LogisticRegression`):** 80/20 train/test split (`random_state=42`, 3,482 train / 871 test rows) using `LogisticRegression(random_state=42)` after dropping `Experience`.

---

## 4. Evaluation Results

### Predictive Performance (Test Set, $n = 871$)
| Model | Accuracy | Precision | Recall | F1-Score | Confusion Matrix (`[[TN, FP], [FN, TP]]`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression (`StandardScaler`) | **96.90%** | **77.50%** | **63.27%** | **69.66%** | `[[813, 9], [18, 31]]` |

### Statistical Summary (`statsmodels.Logit`, $n = 4,353$)
| Metric / Predictor | Value / Standardized Coef | Statistical Significance |
| :--- | :---: | :---: |
| Pseudo $R^2$ (McFadden) | **0.6154** | LLR $p = 1.676 \times 10^{-261}$ |
| Log-Likelihood | **-392.34** (vs. LL-Null `-1020.2`) | Converged in 10 iterations |
| `Income` (standardized sklearn coef) | **+2.361** | $p < 0.001$ ($z = 17.019$) |
| `Education` (standardized sklearn coef) | **+1.257** | $p < 0.001$ ($z = 11.395$) |
| `CD.Account` (standardized sklearn coef) | **+0.798** | Significant positive driver |
| `CCAvg` (standardized sklearn coef) | **+0.689** | $p < 0.001$ ($z = 8.394$) |
| `Family` (standardized sklearn coef) | **+0.605** | $p < 0.001$ ($z = 6.155$) |

---

## 5. Key Findings, Conclusion & Recommendations
- **Key Conversion Drivers:** Higher annual `Income`, advanced `Education` level, holding a Certificate of Deposit (`CD.Account`), higher monthly credit card spend (`CCAvg`), and larger `Family` size strongly increase personal loan acceptance odds. Meanwhile, `ZIP.Code` ($p = 0.537$) and `Mortgage` ($p = 0.740$) were statistically insignificant.
- **Error Profile:** Only 9 false positives occurred out of 822 non-loan test customers (98.9% specificity), while 18 of 49 positive loan prospects were missed (63.27% recall) due to the 15:1 class imbalance.
- **Recommendations:**
  1. Apply stratified splitting (`stratify=y`) and `class_weight='balanced'` or threshold tuning to lift minority-class recall for marketing outreach.
  2. One-hot encode `Education` (1/2/3) and drop `ZIP.Code` to avoid imposing linear spacing on ordinal categories or noisy postal codes.
  3. Consider winsorizing extreme `Income`/`CCAvg`/`Mortgage` values instead of dropping 647 affluent customers—high-income customers are actually the prime target segment for personal loans.
