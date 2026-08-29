# Data Analytics L1 Task 3 – Data Cleaning

## Overview

This project focuses on cleaning and validating a messy employee dataset using Python and Pandas.

The main goal was to identify and handle missing values, invalid values, inconsistent data types, outliers, and duplicate records while preserving valid information.

## Tools Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Cleaning Actions Performed

- Checked the dataset structure, column names, and data types.
- Checked for missing values.
- Filled missing `Age` values using the median age of 30.0.
- Filled missing `Salary` values using the median salary of 85,547.87.
- Converted `Join_Date` from string format to datetime format.
- Checked categorical values in `Status`, `Performance_Score`, and `Department_Region`.
- Used the IQR method to investigate outliers in `Age`, `Salary`, and `Phone`.
- No statistical IQR outliers were detected.
- Investigated the `Phone` column using business rules.
- Found 1,020 negative phone values, which are invalid phone numbers.
- Replaced the invalid negative phone values with `NaN` rather than converting them to positive numbers.
- Checked for duplicate rows; no duplicate rows were found.
- Converted columns to appropriate data types.
- Performed final validation checks.

## Final Validation

| Validation Check | Result |
|---|---:|
| Age outside 18–65 | 0 |
| Negative salaries | 0 |
| Invalid phone values | 0 |
| Missing Age | 0 |
| Missing Salary | 0 |
| Duplicate rows | 0 |
| Final rows | 1,020 |
| Final columns | 12 |

## Output

The cleaned dataset was exported as:

`Cleaned_Employee_Dataset.csv`

## Project Files

- `cleaning_data.ipynb` – Jupyter Notebook containing the data cleaning process.
- `Messy_Employee_dataset.csv` – Original dataset.
- `Cleaned_Employee_Dataset.csv` – Cleaned dataset.
- `README.md` – Project documentation.
