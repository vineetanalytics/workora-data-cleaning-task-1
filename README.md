# Workora Data Analytics Task 1 - Data Cleaning & Structural Validation

## Project Overview

This project focuses on cleaning and validating raw customer data to make it analysis-ready. The objective was to transform an unstructured dataset into a reliable dataset by handling data quality issues such as missing values, duplicates, inconsistent formats, and invalid entries.

## Objectives

- Clean and standardize raw customer data
- Remove duplicate records
- Handle missing values with documented decisions
- Validate data types and formats
- Standardize categorical values
- Perform structural validation checks
- Export a clean CSV file ready for analysis

## Tools & Technologies Used

- Python
- Pandas
- Jupyter Notebook
- CSV Data Processing
- Data Validation Techniques

## Data Cleaning Process

### 1. Data Inspection
- Checked dataset structure, columns, missing values, and unique values
- Identified data quality issues

### 2. Data Cleaning
Performed:
- Duplicate record removal
- Missing value handling
- Data type correction
- Date format standardization
- Text/category standardization
- Invalid value correction

### 3. Data Validation
Verified:
- One row per CustomerID
- Correct date formats (YYYY-MM-DD)
- Numeric columns contain valid numbers
- Category values follow consistent naming
- Clean dataset passes quality checks

## Project Files

| File | Description |
|------|-------------|
| `zephyrlink_cleaning.ipynb` | Python notebook containing the complete cleaning workflow |
| `zephyrlink_customers_clean.csv` | Final cleaned dataset |
| `cleaning-log.pdf` | Documentation of cleaning decisions |
| `cleaning-log.docx` | Editable cleaning log |

## Key Skills Demonstrated

- Data Cleaning
- Data Quality Validation
- Missing Data Handling
- Duplicate Detection
- Data Transformation
- Pandas Data Processing
- Analytical Dataset Preparation

## Final Outcome

The raw customer dataset was successfully transformed into a clean, structured, and analysis-ready CSV file suitable for further analysis and visualization.
