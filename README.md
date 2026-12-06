# Applied Machine Learning & Data Analytics Portfolio

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML%20Pipelines-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analytics-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

**Author:** Muhammadjon Merzaqulov  
**Portfolio Website:** [muhammadjon.uz](https://muhammadjon.uz) · **GitHub:** [@muhammadjon-merzaqulov](https://github.com/muhammadjon-merzaqulov)

A curated, reproducible collection of end-to-end **Machine Learning, Econometric Modeling, Statistical Sampling, and ETL Data Cleaning** projects in Python. Every project folder contains preserved, executed Jupyter notebooks alongside a standalone **`REPORT.md`** documenting exact dataset shapes, preprocessing decisions, statistical tests, and model evaluation metrics.

---

## Repository Architecture

```text
applied-ml-and-data-analytics/
├── README.md
├── requirements.txt
├── .gitignore
├── datasets/
│   ├── README.md                                        # Full Data Dictionary & schema documentation
│   ├── SocialNetworkAds.csv
│   ├── ai_job_dataset.csv
│   ├── bankloan.csv
│   ├── employee_data.csv
│   ├── house_price.xlsx
│   ├── mid_term_data.csv
│   ├── student_performance_dataset(xlsx).xlsx
│   ├── weather_forecast_data.csv
│   └── Copy of BOB_Source.xlsx
├── 03-classification-and-regression/
│   ├── weather-rain-forecast/                           # Logistic Regression on weather telemetry
│   │   ├── Logistic_weather_forecast.ipynb
│   │   └── REPORT.md
│   ├── bank-loan-approval/                              # Credit risk Logit + Logistic Regression
│   │   ├── Logistic_Bankloan.ipynb
│   │   └── REPORT.md
│   ├── social-network-ads-conversion/                   # Ad purchase propensity classification
│   │   ├── Logistic_Social_Network.ipynb
│   │   └── REPORT.md
│   ├── student-performance-prediction/                  # Logistic Regression vs. GridSearch k-NN
│   │   ├── knn_vs_logistic.ipynb
│   │   └── REPORT.md
│   ├── employee-salary-modeling/                        # Linear, Polynomial (deg=2) & k-NN Regression
│   │   ├── knn_vs_linear_regression.ipynb
│   │   └── REPORT.md
│   ├── king-county-house-prices/                        # King County valuation & regression benchmarks
│   │   ├── ky_king.ipynb
│   │   ├── linear_regression.ipynb
│   │   └── REPORT.md
│   ├── student-placement-midterm/                       # Placement Logit + Academic Performance OLS
│   │   ├── Midterm.ipynb
│   │   └── REPORT.md
│   └── ai-job-market-analysis/                          # 15k AI postings skill & salary modeling
│       ├── hire_data.ipynb
│       └── REPORT.md
└── 04-data-cleaning-and-foundations/
    ├── nashville-housing-cleaning/                      # 56k property records ETL & address parsing
    │   ├── Nashville_Cleaning_Pandas.ipynb
    │   └── REPORT.md
    ├── data-cleaning-pipeline/                          # 3-source CRM cleanup & SQLite ingestion
    │   ├── Data_Cleaning_Project.ipynb
    │   └── REPORT.md
    └── feature-encoding-and-sampling/                   # Encoding, sampling CIs & k-NN tuning
        ├── encoding.ipynb
        ├── sampling.ipynb
        ├── HW_sampling.ipynb
        ├── knn.ipynb
        └── REPORT.md
```

---

## Master Project Summary

| Module & Project | Domain | Algorithms & Techniques | Best Achieved Metric | Report |
| :--- | :--- | :--- | :--- | :--- |
| **Weather Rain Forecast** | Meteorology | Logistic Regression, `StandardScaler`, IQR Audit | **93.20% Accuracy** / 67.92% F1 | [REPORT.md](03-classification-and-regression/weather-rain-forecast/REPORT.md) |
| **Bank Loan Approval** | Retail Banking | `statsmodels.Logit`, Logistic Regression, Multicollinearity Removal | **96.90% Accuracy** / 69.66% F1 (Pseudo $R^2$ 0.6154) | [REPORT.md](03-classification-and-regression/bank-loan-approval/REPORT.md) |
| **Social Network Ads Conversion** | Digital Marketing | Logistic Regression, Dummy Encoding | **88.75% Accuracy** | [REPORT.md](03-classification-and-regression/social-network-ads-conversion/REPORT.md) |
| **Student Performance Prediction** | Education Analytics | Logistic Regression vs. k-NN (`GridSearchCV`, 5-fold CV) | **98.00% Accuracy** / **95.83% F1** (LogReg) | [REPORT.md](03-classification-and-regression/student-performance-prediction/REPORT.md) |
| **Employee Salary Modeling** | HR & Compensation | Linear Regression, Polynomial (`deg=2`), k-NN (`k=3,5,7`) | **$R^2$ = 64.33%** / MAE \$20,709.05 (Poly `deg=2`) | [REPORT.md](03-classification-and-regression/employee-salary-modeling/REPORT.md) |
| **King County House Prices** | Real Estate Valuation | SLR, MLR, Polynomial (`deg=2`) + Advertising & Study Benchmarks | **$R^2$ = 0.6059** / MAE \$102,740.13 (King County) · **$R^2$ = 0.90** (Ads) | [REPORT.md](03-classification-and-regression/king-county-house-prices/REPORT.md) |
| **Student Placement Midterm** | Campus Placement | `statsmodels.Logit`, Logistic Regression, Multiple Linear Regression | **90.33% Accuracy** / 68.18% F1 (Pseudo $R^2$ 0.5150) | [REPORT.md](03-classification-and-regression/student-placement-midterm/REPORT.md) |
| **AI Job Market Analysis** | AI Labor Market | Skill Multi-Hot Encoding, `statsmodels.OLS`, Linear vs. Poly (`deg=2`) | **$R^2$ = 68.72%** / MAE \$22,927.33 (Poly `deg=2`) | [REPORT.md](03-classification-and-regression/ai-job-market-analysis/REPORT.md) |
| **Nashville Housing Cleaning** | Municipal Real Estate ETL | `ParcelID` Self-Join Imputation, Regex Parsing, Deduplication | **56,477 → 56,374** clean rows (0 missing addresses/owners) | [REPORT.md](04-data-cleaning-and-foundations/nashville-housing-cleaning/REPORT.md) |
| **Multi-Source Customer Cleaning** | CRM ETL & SQL | Multi-Delimiter Parsing, String Normalization, `sqlite3` Load | **29,999 → 29,491** clean SQLite rows (0 nulls) | [REPORT.md](04-data-cleaning-and-foundations/data-cleaning-pipeline/REPORT.md) |
| **Feature Encoding & Sampling** | ML Foundations & Stats | `OneHotEncoder`, `LabelEncoder`, $t$-CIs (`N=97,297`), k-NN `GridSearchCV` | **94.72% 5-fold CV Accuracy** (`k=11` on Placement) | [REPORT.md](04-data-cleaning-and-foundations/feature-encoding-and-sampling/REPORT.md) |

---

## Datasets Overview

All local datasets (`< 5 MB`) reside in [`datasets/`](datasets/) with updated relative paths (`../../datasets/...`) inside the notebooks. Larger files (`> 5 MB`, such as `Nashville Housing Data for Data Cleaning.xlsx` at 6.07 MB) are excluded from Git via [`.gitignore`](.gitignore) and fully documented with column schemas and reproducible source links in the **[Datasets Data Dictionary](datasets/README.md)**.

---

## Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/muhammadjon-merzaqulov/applied-ml-and-data-analytics.git
cd applied-ml-and-data-analytics

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook
```
