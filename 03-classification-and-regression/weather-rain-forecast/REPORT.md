# Weather Rain Forecast — Analytical Report

**Notebook:** [`Logistic_weather_forecast.ipynb`](Logistic_weather_forecast.ipynb)  
**Dataset:** [`../../datasets/weather_forecast_data.csv`](../../datasets/weather_forecast_data.csv)  

---

## 1. Executive Summary & Objective
Short-term precipitation forecasting is critical for agriculture, logistics, and daily operations. This project builds a binary classification pipeline using **Logistic Regression** to predict whether rain will occur (`Rain` = `rain` vs. `no rain`) from five continuous meteorological measurements: temperature, humidity, wind speed, cloud cover, and atmospheric pressure. On a held-out 20% test split (500 observations), the model achieves **93.20% overall accuracy**, **73.47% precision**, **63.16% recall**, and a **67.92% F1-score**.

---

## 2. Dataset & Preprocessing
- **Shape & Schema:** 2,500 rows × 6 columns (`Temperature`, `Humidity`, `Wind_Speed`, `Cloud_Cover`, `Pressure`, `Rain`), consuming 117.3+ KB in memory with **0 missing values** and **0 duplicate rows**.
- **Feature Ranges & Distributions:**
  - `Temperature`: 10.00–35.00 °C (mean 22.58, std 7.33)
  - `Humidity`: 30.01–100.00% (mean 64.35, std 19.95)
  - `Wind_Speed`: 0.01–20.00 (mean 9.91, std 5.78)
  - `Cloud_Cover`: 0.02–100.00% (mean 49.66, std 29.12)
  - `Pressure`: 980.01–1049.99 hPa (mean 1014.31, std 20.20)
- **Outlier & Multicollinearity Checks:** Interquartile Range (IQR) screening detected **0 outliers** across all five numerical features. Correlation analysis showed virtually orthogonal predictors (`|r| <= 0.032` across all feature pairs).
- **Target Distribution & Encoding:** `Rain` is imbalanced with **2,186 `no rain` (87.44%)** and **314 `rain` (12.56%)** records; mapped cleanly to `{'no rain': 0, 'rain': 1}`.
- **Scaling:** All numerical features were standardized using `StandardScaler` fit strictly on the training set and applied to the test set.

---

## 3. Models & Methodology
- **Train/Test Split:** 80% training (2,000 rows) / 20% testing (500 rows) with `random_state=42`.
- **Model:** `LogisticRegression(random_state=42)` trained on standardized features.
- **Evaluation Suite:** Confusion matrix heatmap, Accuracy, Precision, Recall (Sensitivity), and F1-Score.
- *Execution Note:* Cell 23 shows an out-of-order Colab `NameError` trace from an earlier run prior to fitting `LR` in cell 22; subsequent evaluation cells (26–37) executed on the fitted model.

---

## 4. Evaluation Results

| Model | Test Size | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression (`StandardScaler`) | 500 | **93.20%** | **73.47%** | **63.16%** | **67.92%** |

---

## 5. Key Findings, Conclusion & Recommendations
- **Accuracy vs. Class Imbalance:** While 93.20% accuracy appears high, an 87.44% majority baseline (`no rain`) inflates raw accuracy. Precision (73.47%) shows that nearly three out of four rain predictions are true positives, whereas 63.16% recall indicates roughly 37% of actual rain events are missed (false negatives).
- **Predictor Independence:** Near-zero pairwise correlation (`|r| <= 0.032`) eliminates multicollinearity concerns for linear coefficients.
- **Recommendations:**
  1. Test `class_weight='balanced'` or tune the decision threshold below `0.50` to trade slight precision for higher rain-event recall.
  2. Benchmark non-linear classifiers (Random Forest, Gradient Boosting, or RBF-SVM) to capture interaction thresholds (e.g., simultaneous high humidity and high cloud cover).
  3. Add ROC-AUC and Precision-Recall AUC curves to compare threshold sensitivity systematically.
