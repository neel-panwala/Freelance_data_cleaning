# Customer Data Cleaning with Python

## Project Overview
A small, reproducible customer data-cleaning workflow using Python and Pandas.

## Tools Used
- Python 3
- Pandas (see `requirements.txt`)
- Jupyter Notebook

## Dataset
A small sample customer dataset: customer IDs, names, ages and cities
(`data/raw/customers_raw.csv`).

## Data Quality Issues Identified
- Missing value in the `Age` column (Customer 102).
- Inconsistent capitalization in `City` (`ahmedabad` vs `Ahmedabad`).
- Potential duplicate: Customers 101 and 103 share Name, Age and City but have
  different IDs. A full-row check misses this because `Customer_ID` is unique.

## Cleaning Operations
- Inspected shape, data types and missing values.
- Checked exact duplicates and potential duplicates on `Name + Age + City`.
- Standardized `City` (trim whitespace, Title Case).
- Stored `Age` as a nullable integer (`22`, not `22.0`).
- Exported the cleaned dataset and a summary report from the notebook.

## Results
| Metric | Result |
|---|---|
| Original / final rows | 4 / 4 |
| Missing values remaining | 1 |
| Exact duplicate rows | 0 |
| Potential duplicate rows (Name+Age+City) | 2 (flagged, not removed) |
| Standardized columns | City |

## Important Notes
- The missing age was intentionally kept: no reliable source exists to fill it.
- Customers 101 and 103 were **flagged, not deleted**; confirm with the data owner
  whether they are the same person.

## How to Run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook 01_data_cleaning.ipynb   # Run All
```
Running the notebook regenerates `data/cleaned/customers_cleaned.csv` and
`reports/cleaning_report.csv`.

## Project Structure
- `data/raw/` — original input data
- `data/cleaned/` — processed dataset
- `notebooks/` — cleaning notebook
- `reports/` — cleaning summary

## Author
Aspiring Data Analyst | Python | Pandas | Data Cleaning
