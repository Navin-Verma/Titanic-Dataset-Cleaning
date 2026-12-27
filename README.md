
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458)
![NumPy](https://img.shields.io/badge/NumPy-Data%20Processing-013243)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

# TITANIC DATASET CLEANING AND PREPROCESSING

A Python-based data cleaning and preprocessing project focused on improving data quality, handling missing values, identifying inconsistencies, detecting potential outliers, and preparing the Titanic dataset for further analysis.

---

## Project Overview

This project involves examining and cleaning the Titanic dataset using Python and Pandas.

The primary objective was to assess the quality of the raw dataset, identify data quality issues, apply appropriate cleaning techniques, and generate a cleaned dataset suitable for further analysis.

The project also includes a before-and-after comparison to evaluate the changes made during the cleaning process.

---

## Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Titanic Dataset |
| Initial Rows | 891 |
| Initial Columns | 12 |
| Final Rows | 891 |
| Final Columns | 11 |
| Data Format | CSV |

---

## Data Cleaning Process

### 1. Initial Data Inspection
- Examined the dataset using `head()`, `shape()`, and `info()`.
- Reviewed statistical summaries using `describe()`.
- Inspected column names and data types.
- Examined unique values and missing-value distributions.

### 2. Data Quality Assessment
Created a Data Quality Report to examine:
- Data types
- Missing values
- Unique values
- Duplicate records

### 3. Missing Value Treatment

The following columns contained missing values:

| Column | Treatment |
|---|---|
| Age | Filled using median |
| Embarked | Filled using mode |
| Cabin | Dropped due to approximately 78% missing values |

The Cabin column was removed because retaining a column with such a high proportion of missing values could introduce unnecessary complexity.

### 4. Duplicate Detection
- Checked for duplicate rows.
- No duplicate records were found.
- No rows were removed during this process.

### 5. Data Consistency and Standardization
- Examined categorical columns for inconsistencies.
- Checked unwanted leading and trailing spaces.
- Verified the consistency of values in relevant columns.

No significant standardization issues were identified.

### 6. Outlier Detection

Applied the **Interquartile Range (IQR) method** to identify potential outliers in the following numerical columns:

- Age
- Fare
- SibSp
- Parch

Potential outliers were examined to determine whether they represented invalid observations.

**Important:** No outliers were removed because the identified observations were considered valid passenger information.

### 7. Data Type Verification
- Examined the data types after cleaning.
- Verified that the existing data types were appropriate.
- No data type conversions were required.

---

## Before vs After Cleaning

A comparison was performed using four metrics:

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 891 | 891 |
| Columns | 12 | 11 |
| Missing Values | Present | 0 |
| Duplicate Rows | 0 | 0 |

The reduction in columns resulted from removing the Cabin column.

All missing values were handled, while the original number of rows remained unchanged.

---

## Tools & Technologies

- **Python** – Core programming language.
- **Pandas** – Data manipulation and cleaning.
- **NumPy** – Numerical operations.
- **Jupyter Notebook** – Interactive development environment.

---

## Key Skills Demonstrated

- Data Quality Assessment
- Missing Value Treatment
- Duplicate Detection
- Data Consistency Checks
- Data Standardization Assessment
- Outlier Detection using IQR
- Statistical Analysis
- Data Type Verification
- Before-and-After Data Comparison
- CSV File Handling

---

## Project Structure

```text
Titanic-Dataset-Cleaning/
│
├── Dataset/
│   └── train.csv
│
├── Output/
│   └── Cleaned_Dataset.csv
│
├── Titanic_Data_Cleaning.ipynb
│
└── README.md
```

---

## Project Status

**Completed**

The project successfully addressed the identified data quality issues and produced a cleaned dataset ready for further exploratory data analysis and machine learning applications.

---

## Author

**Navin Verma**

GitHub: https://github.com/Navin-Verma
