# Social Network Ads Conversion — Analytical Report

**Notebook:** [`Logistic_Social_Network.ipynb`](Logistic_Social_Network.ipynb)  
**Dataset:** [`../../datasets/SocialNetworkAds.csv`](../../datasets/SocialNetworkAds.csv)  

---

## 1. Executive Summary & Objective
Targeting digital advertisements effectively requires estimating which users are likely to convert based on demographic and income signals. This project applies **Logistic Regression** to predict whether a social network user purchases an advertised product (`Purchased` $\in \{0, 1\}$) using `Gender`, `Age`, and `EstimatedSalary`. On the 20% test split (80 users), the baseline Logistic Regression classifier achieves **88.75% accuracy**.

---

## 2. Dataset & Preprocessing
- **Shape & Schema:** 400 rows × 5 columns (`User ID`, `Gender`, `Age`, `EstimatedSalary`, `Purchased`). `User ID` was dropped prior to analysis, leaving 4 modeling columns with **0 missing values**.
- **Descriptive Statistics:**
  - `Age`: range 18–60 years (mean 37.66, median 37.00, std 10.48)
  - `EstimatedSalary`: range \$15,000–\$150,000 (mean \$69,742.50, median \$70,000.00, std \$34,096.96)
  - `Purchased`: **257 non-purchasers (64.25%)** vs. **143 purchasers (35.75%)**
  - `Gender`: **204 Female (51.0%)** vs. **196 Male (49.0%)** — well balanced.
- **Outliers & Duplicates:** IQR screening on `EstimatedSalary` (`[0, 155,500]`) found **0 outliers**. Calling `df[df.duplicated()]` printed **20 rows** sharing identical `Gender`, `Age`, `EstimatedSalary`, and `Purchased` values (after `User ID` removal); these rows were retained in the 400-row dataset.
- **Encoding & Correlation:** `Gender` was dummy-encoded (`pd.get_dummies(..., drop_first=True)` → `Gender_Male`). Pairwise feature correlations were low (`Age` vs. `EstimatedSalary`: $r = 0.155$; `Gender_Male` vs. `Age`: $r = -0.074$; `Gender_Male` vs. `EstimatedSalary`: $r = -0.060$).

---

## 3. Models & Methodology
- **Train/Test Split:** 80% training (320 rows) / 20% testing (80 rows) with `random_state=42`.
- **Model:** `LogisticRegression(random_state=42)` trained directly on unscaled `[Age, EstimatedSalary, Gender_Male]`.
- **Evaluation:** `accuracy_score` computed on `X_test`.

---

## 4. Evaluation Results

| Model | Scaling Applied | Test Size | Accuracy |
| :--- | :---: | :---: | :---: |
| Logistic Regression | None (raw features) | 80 | **88.75%** |

---

## 5. Key Findings, Conclusion & Recommendations
- **Strong Linear Baseline:** Even without feature scaling, Logistic Regression correctly classified 71 of 80 test users (**88.75% accuracy**), significantly outperforming the 64.25% majority-class baseline.
- **Scale Sensitivity:** Because `EstimatedSalary` (up to 150,000) is three orders of magnitude larger than `Age` (18–60) and `Gender_Male` (0/1), unscaled L2 regularization in `LogisticRegression` penalizes `Age` and `Gender_Male` disproportionately.
- **Recommendations:**
  1. Insert `StandardScaler` inside a scikit-learn `Pipeline` before `LogisticRegression` and compare coefficients/convergence.
  2. Expand evaluation beyond accuracy to Precision, Recall, F1-Score, ROC-AUC, and a confusion matrix.
  3. Benchmark non-linear classifiers (`KNeighborsClassifier`, RBF-SVM, or Decision Tree) because purchase propensity in social-ads data often exhibits sharp age-by-salary interaction boundaries.
