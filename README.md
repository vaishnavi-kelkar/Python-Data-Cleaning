# Python Data Cleaning — Customer Dataset

**Author:** Vaishnavi Kelkar

## Overview
A practical data wrangling exercise on a deliberately messy customer dataset (200+ records) containing duplicates, missing values, inconsistent text formatting, invalid values, and mixed date formats — common real-world data quality issues.

## Tools Used
- Python (pandas, numpy)
- Jupyter Notebook

## Cleaning Steps Performed
1. **Removed duplicate rows** — duplicates can inflate counts and skew totals
2. **Standardized text formatting** — fixed inconsistent casing and whitespace in the City column (e.g. `'bangalore'`, `'MUMBAI'`, `'udupi  '` → `'Bangalore'`, `'Mumbai'`, `'Udupi'`)
3. **Handled missing values** — filled Age/Purchase_Amount with median, City with mode; dropped rows missing Signup_Date since it's critical for time-based analysis
4. **Fixed invalid/outlier values** — corrected impossible Age values (negative, 200+) and capped Purchase_Amount outliers at the 95th percentile
5. **Normalized date formats** — converted multiple date formats (`2025-01-15`, `2025/02/20`, `15-03-2025`) into a single consistent datetime type

## Why This Matters
Dirty data leads to wrong conclusions. Duplicate rows inflate revenue totals, inconsistent text breaks `groupby()` operations, and outliers distort averages. Cleaning data properly before analysis ensures any insights built on top of it are accurate and trustworthy — this is the foundation of any reliable Data Analyst workflow.

## Files
- `Python_Data_Cleaning.ipynb` — full notebook with code, explanations, and output at each step
- `raw_customer_data.csv` — original messy dataset
- `cleaned_customer_data.csv` — final cleaned output

## How to Run
```bash
pip install pandas numpy jupyter
jupyter notebook Python_Data_Cleaning.ipynb
```
