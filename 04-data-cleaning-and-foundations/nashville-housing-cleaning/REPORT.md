# Nashville Housing Data Cleaning — Analytical Report

**Notebook:** [`Nashville_Cleaning_Pandas.ipynb`](Nashville_Cleaning_Pandas.ipynb)  
**Dataset:** `../../datasets/Nashville Housing Data for Data Cleaning.xlsx` *(gitignored due to 6.07 MB size; documented in [`../../datasets/README.md`](../../datasets/README.md); loaded directly via Google Sheets export URL in notebook)*  

---

## 1. Executive Summary & Objective
Raw municipal real estate transaction exports frequently contain missing property addresses, unparsed multi-part address strings, inconsistent categorical flags, duplicate deed transfers, and missing owner records. This project builds a reproducible **Pandas data-cleaning and normalization pipeline** for **56,477 Nashville housing transactions** (2013–2019), resolving structural anomalies and expanding the schema from 19 raw columns to 24 analysis-ready fields across **56,374 deduplicated records**, followed by sale-price time-series visualization.

---

## 2. Dataset & Preprocessing
- **Raw Dataset:** **56,477 rows × 19 columns** (`Sheet1`, 8.2+ MB in memory):
  - `UniqueID `, `ParcelID`, `LandUse`, `PropertyAddress`, `SaleDate`, `SalePrice`, `LegalReference`, `SoldAsVacant`, `OwnerName`, `OwnerAddress`, `Acreage`, `TaxDistrict`, `LandValue`, `BuildingValue`, `TotalValue`, `YearBuilt`, `Bedrooms`, `FullBath`, `HalfBath`.
- **Sale Price Profile:** `SalePrice` spans \$50 to \$54,278,060 (median **\$205,100**, mean **\$327,226.40**, std **\$929,832.60**).
- **Transformation Pipeline Executed:**
  1. **Relational Self-Join Imputation (`PropertyAddress`):** 29 transactions lacked `PropertyAddress` (`56,448` non-null). Grouping by `ParcelID` to extract each parcel's valid address (`property_map`) and filling via `.fillna(df['ParcelID'].map(property_map))` reduced missing `PropertyAddress` values from **29 to 0**.
  2. **Address Decomposition (`PropertyAddress` & `OwnerAddress`):**
     - Regex/string parsing extracted `P_A_num` (street number), `P_A_street` (street name), and `P_A_city` (municipality) from `PropertyAddress`.
     - Regex/string parsing extracted `Owner_A_num`, `Owner_A_street`, `Owner_A_city`, and `Owner_A_state` from `OwnerAddress`.
     - Dropped the two raw composite address columns (`PropertyAddress`, `OwnerAddress`), expanding the schema from **19 to 24 columns**.
  3. **Categorical Standardization (`SoldAsVacant`):** Unified inconsistent `'Y'` (52) and `'N'` (399) abbreviations into `'Yes'` and `'No'`, yielding clean binary counts: **`No`: 51,802** (91.72%) and **`Yes`: 4,675** (8.28%).
  4. **Deduplication:** Evaluated duplicate records across 23 business columns (`ParcelID`, `LandUse`, `SaleDate`, `SalePrice`, `LegalReference`, `SoldAsVacant`, `OwnerName`, valuation fields, structural attributes, and parsed address parts), removing **103 exact duplicate transactions** (**56,477 → 56,374 rows**).
  5. **Missing Owner Handling (`OwnerName`):** Filled **31,159** remaining null `OwnerName` entries (55.27% of deduplicated rows) with `'Unknown'` (**0 remaining nulls**).

---

## 3. Models & Methodology
This project focuses on **automated ETL data cleaning, string normalization, and exploratory time-series visualization** rather than predictive modeling:
- Relational key imputation via Pandas `groupby().first().dropna()` + `.map()` (equivalent to a SQL self-join `COALESCE`).
- Vectorized regex extraction (`str.extract(r'^(\d+)')`, `str.extract(r'^\d+\s+([A-Za-z\s]+)')`) and delimiter parsing (`str.split(",")`).
- Schema standardization, deduplication, `pd.to_datetime(..., errors='coerce')` coercion, and chronological `seaborn.lineplot` visualization of `SalePrice` across 2013–2019 (plus two illustrative time-series plots in cells 21–25).

---

## 4. Evaluation Results

| Cleaning Stage | Metric / Change | Before | After |
| :--- | :--- | :---: | :---: |
| `PropertyAddress` Imputation (`ParcelID` map) | Missing values | 29 | **0** |
| Address Decomposition | Total schema columns | 19 | **24** (7 parsed components) |
| `SoldAsVacant` Normalization | Distinct label variants | 4 (`No`, `Yes`, `N`, `Y`) | **2** (`No`: 51,802 / `Yes`: 4,675) |
| Business-Key Deduplication | Total property records | 56,477 | **56,374** (−103 duplicates) |
| `OwnerName` Standardization | Missing values | 31,159 | **0** (imputed `'Unknown'`) |

---

## 5. Key Findings, Conclusion & Recommendations
- **Key Insights:** Nearly 100% of missing `PropertyAddress` rows belonged to multi-transaction parcels (`ParcelID`), allowing zero-loss deterministic recovery without dropping records. Over half of transactions lacked tax-assessor owner details (`OwnerName` / `OwnerAddress`), concentrated in condo and recent subdivision sales.
- **Recommendations:**
  1. Strip trailing whitespace from `'UniqueID '` column header (`df.columns = df.columns.str.strip()`) and normalize internal double-spaces in parsed street names (e.g., `'FOX CHASE  DR'`).
  2. Note that `df['P_A_street'] = df['PropertyAddress'].str.replace(",", "").str.split(" ", n=2).str[1:].str.join(" ")` currently retains the city name inside `P_A_street` (e.g., `'FOX CHASE DR GOODLETTSVILLE'`); splitting on `","` first before extracting the street token isolates street names cleanly.
  3. Filter or investigate extreme low/high `SalePrice` entries (e.g., \$50 non-arm's-length transfers vs. \$54.28M commercial portfolio sales) before training downstream housing valuation models, and persist the cleaned dataset to Parquet/SQLite.
