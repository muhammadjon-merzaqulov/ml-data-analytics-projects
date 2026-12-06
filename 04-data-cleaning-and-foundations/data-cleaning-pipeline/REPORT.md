# Multi-Source Customer Data Cleaning Pipeline — Analytical Report

**Notebook:** [`Data_Cleaning_Project.ipynb`](Data_Cleaning_Project.ipynb)  
**External Source Files (Colab):** `/content/sample_data/data/only_wood_customer_us_1.csv`, `_2.csv`, `_3.csv` *(documented in [`../../datasets/README.md`](../../datasets/README.md))*  

---

## 1. Executive Summary & Objective
Enterprise CRM migrations frequently require consolidating heterogeneous, corrupted customer exports into a single relational database. This project builds a Python/Pandas ETL pipeline that ingests **three structurally incompatible US customer CSV files** (`df1`, `df2`, `df3` totaling 29,999 raw rows), repairs delimiter mismatches, missing headers, backslash/quote corruptions, embedded type prefixes, and inconsistent country/gender codes, merges them into **29,491 standardized records**, and loads the final table into SQLite (`data_ready.db`).

---

## 2. Dataset & Preprocessing
Each raw source file presented distinct structural and formatting defects:

1. **`df1` (`only_wood_customer_us_1.csv`, comma-delimited):**
   - **Raw Shape:** **10,000 rows × 8 columns** (`Gender`, `FirstName`, `LastName`, `UserName`, `Email`, `Age`, `City`, `Country`).
   - **Defects & Fixes:**
     - `Gender` mixed `'Female'`, `'Male'`, `'0'`, `'1'`, `'F'`, `'M'`, and prefixed strings → normalized via `Gender()` to `'Male'` / `'Female'`.
     - `FirstName` / `LastName` had escaped backslashes/quotes (`\Antonetta\""`) and inconsistent casing → stripped via `name()` and `.title()`; **1 null** `FirstName` remained (row `6832`: `Prosacco`).
     - `Email` lowercased; `City` hyphens/underscores replaced with spaces and title-cased; `Country` (8,330 non-null, containing `'12'`, `'United State Of America'`, `NaN`) normalized to `'USA'`; dropped `UserName` → **10,000 × 7**.
2. **`df2` (`only_wood_customer_us_2.csv`, `;`-delimited, missing header row):**
   - **Raw Shape:** **9,999 rows × 5 columns** (`51`, `austin`, `1`, `lorette kutch`, `Kutch.lorette@gmail.com` — the first customer record was read as column names).
   - **Defects & Fixes:** Renamed columns (`Age`, `City`, `Gender`, `Email`), split combined full names (`lorette kutch`) with embedded quotes/backslashes/prefixes into `FirstName` and `LastName` via `name2()`, extracted integer digits from `Age` via `age()`, normalized `Gender` and `City`, assigned `Country = 'USA'`, and parsed `Email` via `email()` (489 raw email nulls) → **9,999 × 7**.
3. **`df3` (`only_wood_customer_us_3.csv`, regex delimiter `\t|,`):**
   - **Raw Shape:** **10,000 rows × 6 columns** (`Gender`, `Name`, `Email`, `Age`, `City`, `Country`), heavily wrapped in synthetic type prefixes (`string_Male`, `"integer_26"`, `string_United_State_Of_America`) with **507 missing `Email` values** (`9,493` non-null).
   - **Defects & Fixes:** Parsed `Name` into `FirstName`/`LastName`, stripped `string_` prefixes from `City`/`Gender`, extracted digits from `Age`, assigned `Country = 'USA'`, and dropped nulls (`df3.dropna(inplace=True)`) → **9,493 × 7**.
4. **Consolidation & SQLite Export:**
   - Concatenated `[df1, df2, df3]` (`29,992` rows) and applied `all_df.dropna()` (removing row `6832` from `df1` with `FirstName=None`) → **29,491 clean rows × 7 columns** (`1.8+ MB` in memory, zero nulls).

---

## 3. Models & Methodology
- **Pipeline Architecture:** Custom Python string-normalization functions (`Gender`, `name`, `name2`, `age`, `email`, `city`) applied across source-specific Pandas ingestion steps, unified via `pd.concat`, and persisted via `sqlite3`:
  ```python
  sql_data = sql.connect("data_ready.db")
  df.to_sql(name="customers", con=sql_data, if_exists="replace")
  ```
- **Note on Source Files:** Executed outputs confirm all 29,491 rows were written to SQLite (`customers` table return value = `29491`). Raw CSVs originated in `/content/sample_data/data/` on Google Colab and are not stored in `datasets/`.

---

## 4. Evaluation Results

| Source Table | Delimiter | Raw Shape | Raw Nulls / Defects | Cleaned Shape |
| :--- | :---: | :---: | :--- | :---: |
| `df1` (`only_wood_customer_us_1.csv`) | `,` | 10,000 × 8 | 1,670 `Country` nulls, 1 `FirstName`, `Gender` codes, backslash names | 10,000 × 7 (9,999 after final `dropna`) |
| `df2` (`only_wood_customer_us_2.csv`) | `;` | 9,999 × 5 | Missing CSV header, 489 `Email` nulls, merged name field | 9,999 × 7 |
| `df3` (`only_wood_customer_us_3.csv`) | `\t\|,` | 10,000 × 6 | 507 `Email` nulls, `"integer_*"` and `string_*` prefixes | 9,493 × 7 |
| **Merged SQLite Table (`customers`)** | **SQLite** | **29,999 raw** | **Unified 7-column schema (`0` nulls)** | **29,491 × 7** |

---

## 5. Key Findings, Conclusion & Recommendations
- **ETL Robustness:** The pipeline successfully harmonizes three wildly inconsistent schemas (`8`, `5`, and `6` columns across comma, semicolon, and mixed tab/comma delimiters) into one clean relational SQLite table (`data_ready.db`).
- **Observed Edge Cases in Notebook Outputs (Recommended Fixes):**
  1. **`df2` Missing Header:** Load `only_wood_customer_us_2.csv` with `header=None, names=['Age', 'City', 'Gender', 'Name', 'Email']` so the first customer (`51, austin, 1, lorette kutch, ...`) is preserved as row 0 rather than lost as column names.
  2. **`email()` Parsing in `df2` & `df3`:** `x.split("_")[1:]` strips only a prefix if an underscore exists, which accidentally turned legitimate emails containing underscores (e.g., `carlo_stokes@gmail.com` → `stokes@gmail.com`) into truncated addresses and turned standard dot-separated emails (`clorinda.wiza@gmail.com`) into empty strings `""`. Replacing with `re.sub(r'^string_', '', str(x)).lower()` preserves every valid email address.
  3. **Invalid Domain / Age Bounds:** Filter placeholder emails like `'forgottoask@woodinc'` and validate `Age` within realistic human bounds before loading into production CRM tables.
