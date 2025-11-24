README – Sales Data Basic Analysis Report
📌 Project Overview

This project focuses on performing a basic exploratory data analysis (EDA) on a sales dataset.
The goal is to understand the structure of the data, check for missing values, analyze numerical features, and generate a beginner-level analytical report.

This helps in assessing data quality, preparing data for modeling, and creating insights useful for business decisions.

📂 Dataset Used

File: sales_data_sample.csv

The dataset contains 25 columns and includes information such as:

Order details

Product information

Customer data

Sales amounts

Territory and location fields

🎯 Objectives

The analysis includes the following tasks:

Load the dataset

Preview the first few rows

Get dataset structure and feature data types

Identify missing values

Handle missing values (basic cleaning using fillna)

Generate summary statistics for numerical columns

Create a basic textual report summarizing key insights

🧠 Key Operations Performed
✔ 1. Load CSV File

Used pandas.read_csv() with a compatible encoding (latin1) to avoid Unicode decoding errors.

✔ 2. Display First Few Rows

Helps validate that the file loaded correctly and understand data patterns.

✔ 3. Check Dataset Information

Total rows and columns

Data types

Memory usage

Useful for understanding dataset structure.

✔ 4. Missing Values Detection

Identified null values in some columns such as:

STATE

POSTALCODE

TERRITORY

These were displayed to evaluate data quality.

✔ 5. Handle Missing Values

A simple cleaning step was applied:

df_filled = df.fillna("Unknown")


This ensures no null values interfere with further analysis.

✔ 6. Numerical Summary Statistics

Generated:

Mean

Maximum

Minimum

for all numerical columns such as:

QUANTITYORDERED

PRICEEACH

SALES

MSRP

This provides insights into the dataset’s numerical distribution.

✔ 7. Generate Basic Text Report

A clean, structured report was generated containing:

Row/column count

Missing values

Numerical statistics

This serves as the project's final output and can be shared with stakeholders.

🧾 Python Code Used

Below is the exact code used to perform the analysis:

import pandas as pd

file_path = "/mnt/data/sales_data_sample.csv"
df = pd.read_csv(file_path, encoding="latin1", engine="python")

print("FIRST FEW ROWS:")
print(df.head(), "\n")

print("DATASET SHAPE (rows, columns):")
print(df.shape, "\n")

print("DATA TYPES:")
print(df.dtypes, "\n")

print("MISSING VALUES IN EACH COLUMN:")
print(df.isnull().sum(), "\n")

df_filled = df.fillna("Unknown")

numeric_cols = df.select_dtypes(include=["int64", "float64"]).columns

print("NUMERICAL COLUMN STATISTICS:\n")
for col in numeric_cols:
    print(f"Column: {col}")
    print(f"  ➤ Average (Mean): {df[col].mean()}")
    print(f"  ➤ Highest (Max):  {df[col].max()}")
    print(f"  ➤ Lowest (Min):   {df[col].min()}\n")

📝 Output Summary
The script successfully produced:
Dataset preview
Structural information
Missing value analysis
Cleaned dataset
Summary statistics
A readable report for business understanding

📌 Conclusion
This analysis provides a strong foundation for:
Data cleaning
Feature exploration
Trend identification
Further machine learning or BI reporting
The project demonstrates proficiency in:
Python
Pandas
Data analysis
Debugging encoding/CSV issues
