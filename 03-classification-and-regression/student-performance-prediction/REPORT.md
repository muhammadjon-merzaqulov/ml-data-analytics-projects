# Student Performance Prediction — Analytical Report

**Notebook:** [`knn_vs_logistic.ipynb`](knn_vs_logistic.ipynb)  
**Dataset:** [`../../datasets/student_performance_dataset(xlsx).xlsx`](../../datasets/student_performance_dataset(xlsx).xlsx)  

---

## 1. Executive Summary & Objective
Early identification of at-risk students allows educators to target academic interventions effectively. This project benchmarks **Logistic Regression** against hyperparameter-tuned **k-Nearest Neighbors (k-NN)** to predict student pass/fail outcomes (`Pass_Fail`) from study habits, attendance, prior exam performance, parental education, and extracurricular indicators. After deduplication and standardization, **Logistic Regression clearly outperforms k-NN**, achieving **98.00% accuracy**, **100.00% precision**, **92.00% recall**, and a **95.83% F1-score** on the test set (vs. 92.00% accuracy and 81.82% F1-score for k-NN at $k=13$).

---

## 2. Dataset & Preprocessing
- **Raw Dataset:** 708 rows × 10 columns (`Student_ID` dropped → 9 columns), 0 missing values.
- **Outliers & Deduplication:** IQR analysis across `Study_Hours_per_Week`, `Attendance_Rate`, `Past_Exam_Scores`, and `Final_Exam_Score` detected **0 outliers**. However, **208 exact duplicate rows** were discovered and removed, yielding **500 unique student records**.
- **Distributions (Post-Deduplication, $n = 500$):**
  - `Gender`: 256 Female / 244 Male
  - `Parental_Education_Level`: High School (135), Bachelors (127), PhD (121), Masters (117)
  - `Internet_Access_at_Home`: No (263) / Yes (237)
  - `Extracurricular_Activities`: No (268) / Yes (232)
  - `Pass_Fail` (Target): **354 `Fail` (70.80%)** vs. **146 `Pass` (29.20%)** — imbalanced.
- **Encoding & Scaling:** All categorical features and `Pass_Fail` were one-hot encoded (`pd.get_dummies(..., drop_first=True)` → target `Pass_Fail_Pass`). All predictors (`Final_Exam_Score` included) were standardized via `StandardScaler`.

---

## 3. Models & Methodology
- **Train/Test Split:** 80% training (400 rows) / 20% testing (100 rows; support: 75 `Fail`, 25 `Pass`) with `random_state=42`.
- **Logistic Regression:** `LogisticRegression(random_state=42)` fit on standardized predictors.
- **k-Nearest Neighbors (k-NN):** Explored $k \in [1, 24]$ via test F1 sweep and 5-fold `GridSearchCV` across the 500 standardized rows. `GridSearchCV` selected **`n_neighbors = 13`** (mean 5-fold CV accuracy = **91.60%**), which was then evaluated on the held-out test split.

---

## 4. Evaluation Results

| Model | Tuning / Config | Accuracy | Precision (`Pass`) | Recall (`Pass`) | F1-Score (`Pass`) | Confusion Matrix (`[[TN, FP], [FN, TP]]`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | `random_state=42` | **98.00%** | **100.00%** | **92.00%** | **95.83%** | `[[75, 0], [2, 23]]` |
| **k-NN Classifier** | `k=13` (`GridSearchCV`, 5-fold CV = 91.60%) | 92.00% | 94.74% | 72.00% | 81.82% | `[[74, 1], [7, 18]]` |

- **Class-Level Details:** Logistic Regression achieved `0.97` precision / `1.00` recall / `0.99` F1 on `Fail` (macro F1 = `0.97`), whereas k-NN (`k=13`) achieved `0.91` precision / `0.99` recall / `0.95` F1 on `Fail` (macro F1 = `0.88`).

---

## 5. Key Findings, Conclusion & Recommendations
- **Why Logistic Regression Wins:** Logistic Regression dominates k-NN across every metric (+6.00 pp accuracy, +20.00 pp recall on passing students, +14.01 pp F1), eliminating false positives completely (`FP = 0`) and missing only 2 of 25 passing students. High-dimensional distance metrics in k-NN are diluted by weaker demographic dummy features (`Parental_Education_Level`, `Gender`), whereas Logistic Regression directly weights linear decision boundaries.
- **Important Methodological Caveat (Target Leakage):** `Final_Exam_Score` was included among the predictor variables in `X`. Because `Pass_Fail` is closely tied to final exam scores, a linear boundary naturally achieves near-perfect separation.
- **Recommendations:**
  1. Remove `Final_Exam_Score` when training an *early-warning* model meant to predict pass/fail risk mid-semester using only `Study_Hours_per_Week`, `Attendance_Rate`, and `Past_Exam_Scores`.
  2. Fit `StandardScaler` strictly on `X_train` inside a `Pipeline` (rather than across the full dataset before splitting) to prevent test-set distribution leakage.
