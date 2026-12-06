# Datasets & Data Dictionary

Centralized storage and schema documentation for all datasets used across the portfolio. Files under **5 MB** are tracked directly in Git; files exceeding 5 MB are excluded via [`.gitignore`](../.gitignore) and fully documented below with exact schema and reproducible source instructions so the repository remains lightweight.

---

## Data Dictionary

| Filename | Size | Rows × Columns | Target Variable | Domain | Tracking Status | Linked Project |
| :--- | ---: | :---: | :--- | :--- | :---: | :--- |
| [`weather_forecast_data.csv`](weather_forecast_data.csv) | 251 KB | 2,500 × 6 | `Rain` (`rain`: 314 / `no rain`: 2,186) | Meteorology | Tracked | [Weather Rain Forecast](../03-classification-and-regression/weather-rain-forecast/REPORT.md) |
| [`bankloan.csv`](bankloan.csv) | 206 KB | 5,000 × 14 | `Personal.Loan` (`1`: 480 / `0`: 4,520) | Retail Banking | Tracked | [Bank Loan Approval](../03-classification-and-regression/bank-loan-approval/REPORT.md) |
| [`SocialNetworkAds.csv`](SocialNetworkAds.csv) | 11 KB | 400 × 5 | `Purchased` (`1`: 143 / `0`: 257) | Digital Marketing | Tracked | [Social Network Ads Conversion](../03-classification-and-regression/social-network-ads-conversion/REPORT.md) |
| [`student_performance_dataset(xlsx).xlsx`](student_performance_dataset(xlsx).xlsx) | 54 KB | 708 × 10 | `Pass_Fail` (`Pass` / `Fail`) | Education Analytics | Tracked | [Student Performance Prediction](../03-classification-and-regression/student-performance-prediction/REPORT.md) |
| [`employee_data.csv`](employee_data.csv) | 14 KB | 400 × 5 | `Salary` (continuous, USD) | HR & Compensation | Tracked | [Employee Salary Modeling](../03-classification-and-regression/employee-salary-modeling/REPORT.md) |
| [`house_price.xlsx`](house_price.xlsx) | 2.04 MB | 21,613 × 17 | `price` (continuous, USD) | Real Estate Valuation | Tracked | [King County House Prices](../03-classification-and-regression/king-county-house-prices/REPORT.md) |
| [`mid_term_data.csv`](mid_term_data.csv) | 372 KB | 10,000 × 10 | `Placement` (`Yes`: 1,659 / `No`: 8,341) | Campus Placement | Tracked | [Student Placement Midterm](../03-classification-and-regression/student-placement-midterm/REPORT.md), [Feature Encoding & Sampling (`knn.ipynb`)](../04-data-cleaning-and-foundations/feature-encoding-and-sampling/REPORT.md) |
| [`ai_job_dataset.csv`](ai_job_dataset.csv) | 2.59 MB | 15,000 × 19 | `salary_usd` (continuous, USD) | AI Labor Market | Tracked | [AI Job Market Analysis](../03-classification-and-regression/ai-job-market-analysis/REPORT.md) |
| [`Copy of BOB_Source.xlsx`](Copy%20of%20BOB_Source.xlsx) | 2.40 MB | 11,076 × 53 | `Gross Profit` / `Revenue Performance` | ATM Network P&L | Tracked | Archival banking dataset (unlinked to notebooks) |
| `Nashville Housing Data for Data Cleaning.xlsx` | 6.07 MB | 56,477 × 19 | N/A (Cleaning Pipeline; `SalePrice`) | Municipal Real Estate | Gitignored (`> 5 MB`) | [Nashville Housing Cleaning](../04-data-cleaning-and-foundations/nashville-housing-cleaning/REPORT.md) |

---

## Large & External Dataset Specifications

### 1. `Nashville Housing Data for Data Cleaning.xlsx` (Gitignored, 6.07 MB)
- **Source URL (used directly by `Nashville_Cleaning_Pandas.ipynb`):**
  `https://docs.google.com/spreadsheets/d/1KGIY8XPcwwX0FtfFZ_enJrlTE71p6f2r/export?format=xlsx`
- **Worksheet:** `Sheet1` (56,477 rows × 19 columns)
- **Exact Schema:**
  - **Identifiers & Metadata:** `UniqueID ` (int64, 56,477 non-null), `ParcelID` (object, 56,477 non-null), `LegalReference` (object, 56,477 non-null)
  - **Property & Location:** `LandUse` (object, 56,477), `PropertyAddress` (object, 56,448 — 29 nulls imputed via `ParcelID` self-join), `OwnerName` (object, 25,261 — 31,216 raw nulls), `OwnerAddress` (object, 26,015), `TaxDistrict` (object, 26,015), `Acreage` (float64, 26,015)
  - **Transaction & Valuation:** `SaleDate` (datetime64, 56,477), `SalePrice` (int64, 56,477), `SoldAsVacant` (object, 56,477 — `'No'`, `'Yes'`, `'N'`, `'Y'`), `LandValue` (float64, 26,015), `BuildingValue` (float64, 26,015), `TotalValue` (float64, 26,015)
  - **Structural Attributes:** `YearBuilt` (float64, 24,163), `Bedrooms` (float64, 24,157), `FullBath` (float64, 24,275), `HalfBath` (float64, 24,144)

### 2. External Colab / Inline Datasets Referenced in Notebooks
The following datasets were executed in Google Colab during notebook creation and are documented from verified cell outputs (raw files are not included in this repository):
- **`Diabetes_and_LifeStyle_Dataset .xlsx`** (97,297 rows × 31 columns — 24 numeric, 7 categorical): Used in [`HW_sampling.ipynb`](../04-data-cleaning-and-foundations/feature-encoding-and-sampling/HW_sampling.ipynb) for population vs. random-sample representativeness analysis.
- **`only_wood_customer_us_1.csv` (10,000 × 8), `only_wood_customer_us_2.csv` (9,999 × 5), `only_wood_customer_us_3.csv` (10,000 × 6):** Multi-delimiter customer records merged and cleaned into 29,491 rows × 7 columns in [`Data_Cleaning_Project.ipynb`](../04-data-cleaning-and-foundations/data-cleaning-pipeline/Data_Cleaning_Project.ipynb).
- **`Advertising.xlsx` (200 × 4: `TV`, `radio`, `newspaper`, `sales`) & `Test.xlsx` (25 × 2: `Hours`, `Scores`):** Introductory regression benchmarks in [`linear_regression.ipynb`](../03-classification-and-regression/king-county-house-prices/linear_regression.ipynb), alongside an inline 10-row `Hours`/`Scores` CSV.
- **Synthetic DataFrames:** Generated programmatically via `numpy.random` in [`encoding.ipynb`](../04-data-cleaning-and-foundations/feature-encoding-and-sampling/encoding.ipynb) (1,500 rows × 7 cols) and [`sampling.ipynb`](../04-data-cleaning-and-foundations/feature-encoding-and-sampling/sampling.ipynb) (300-row stratified sample, 100/300/500 CI draws, and 150-row screen-time/spending study).

---

## Column Schemas for Tracked Datasets

- **`weather_forecast_data.csv`:** `Temperature`, `Humidity`, `Wind_Speed`, `Cloud_Cover`, `Pressure`, `Rain`
- **`bankloan.csv`:** `ID`, `Age`, `Experience`, `Income`, `ZIP.Code`, `Family`, `CCAvg`, `Education`, `Mortgage`, `Personal.Loan`, `Securities.Account`, `CD.Account`, `Online`, `CreditCard`
- **`SocialNetworkAds.csv`:** `User ID`, `Gender`, `Age`, `EstimatedSalary`, `Purchased`
- **`student_performance_dataset(xlsx).xlsx` (`student_performance_dataset`):** `Student_ID`, `Gender`, `Study_Hours_per_Week`, `Attendance_Rate`, `Past_Exam_Scores`, `Parental_Education_Level`, `Internet_Access_at_Home`, `Extracurricular_Activities`, `Final_Exam_Score`, `Pass_Fail`
- **`employee_data.csv`:** `ID`, `Gender`, `Experience (Years)`, `Position`, `Salary`
- **`house_price.xlsx` (`kc_house_data`):** `id`, `date`, `price`, `bedrooms`, `bathrooms`, `sqft_living`, `sqft_lot`, `floors`, `waterfront`, `view`, `condition`, `grade`, `sqft_above`, `sqft_basement`, `yr_built`, `yr_renovated`, `zipcode`
- **`mid_term_data.csv`:** `College_ID`, `IQ`, `Prev_Sem_Result`, `CGPA`, `Academic_Performance`, `Internship_Experience`, `Extra_Curricular_Score`, `Communication_Skills`, `Projects_Completed`, `Placement`
- **`ai_job_dataset.csv`:** `job_id`, `job_title`, `salary_usd`, `salary_currency`, `experience_level`, `employment_type`, `company_location`, `company_size`, `employee_residence`, `remote_ratio`, `required_skills`, `education_required`, `years_experience`, `industry`, `posting_date`, `application_deadline`, `job_description_length`, `benefits_score`, `company_name`
- **`Copy of BOB_Source.xlsx` (`Sheet1`):** 53 ATM operational & financial P&L fields (`Year`, `Month`, `BANK`, `ATM id`, `STATE`, `Effective days`, `Fin Txn`, `Non Fin Txn`, `Monthly Txn`, `AVG Fin Txn`, `AVG Non Fin Txn`, `AVG Total TXN`, `Monthly Rev`, `MHA Revenue`, `ATM Rev Total`, cost components, `Total Cost`, `Gross Profit`, `GROSS PROFIT %`, `Quarter`, `ATM TYPE`, margin/transaction bands, `Category`, `Revenue Performance`, `Up Time`).
