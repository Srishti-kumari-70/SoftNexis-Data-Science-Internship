# Task 1: Data Cleaning & Preprocessing

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-green)
![Data Cleaning](https://img.shields.io/badge/Task-Data%20Cleaning-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Project Overview

This project focuses on cleaning and preprocessing a raw retail store sales dataset using Python.

The dataset contains missing values, inconsistent data formats, and potential outliers. The objective is to improve data quality and prepare a structured dataset for further analysis and machine learning.

## 2. Objective

- Identify and handle missing values.
- Check and remove duplicate records.
- Standardize column names and data formats.
- Correct data types.
- Detect potential outliers using the IQR method.
- Validate and export the cleaned dataset.

## 3. Dataset Information

**Dataset Name:** Retail Store Sales Dataset

| Attribute | Value |
|---|---:|
| Total Records | 12,575 |
| Total Columns | 11 |
| Unique Customers | 25 |
| Product Categories | 8 |
| Payment Methods | 3 |
| Location Types | 2 |
| Final Records | 12,575 |

### Dataset Features

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| customer_id | Customer identifier |
| transaction_date | Date of transaction |
| category | Product category |
| item | Product name |
| price_per_unit | Price of a single product |
| quantity | Number of units purchased |
| total_spent | Total transaction amount |
| payment_method | Payment method used |
| location | Online or in-store transaction |
| discount_applied | Discount status |

## 4. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 5. Project Structure

```text
Task-01-Data-Cleaning/
│
├── README.md
├── task_1.ipynb
├── retail_store_sales.csv
└── cleaned_retail_store_sales.csv
```

## 6. Steps Performed

### Step 1: Import Libraries & Load Dataset

- Imported the required Python libraries.
- Loaded the raw retail store sales CSV file.
- Checked the dataset dimensions.
- Displayed the first five records.

**Initial Dataset Shape:** `(12575, 11)`

### Step 2: Initial Data Inspection

Performed initial data exploration to understand the dataset structure and quality.

- Checked dataset information using `df.info()`.
- Generated descriptive statistics using `df.describe()`.
- Calculated missing value counts and percentages.
- Checked duplicate records.
- Examined unique categorical values.
- Calculated memory usage.

#### Missing Values Before Cleaning

| Column | Missing Values | Percentage |
|---|---:|---:|
| Item | 1,213 | 9.65% |
| Price Per Unit | 609 | 4.84% |
| Quantity | 604 | 4.80% |
| Total Spent | 604 | 4.80% |
| Discount Applied | 4,199 | 33.39% |

**Observation:** Discount Applied contained the highest percentage of missing values.

### Step 3: Deduplication

- Checked exact duplicate rows.
- Checked duplicate transaction IDs.
- Counted unique customers.
- Applied `drop_duplicates()`.
- Validated the dataset after deduplication.

#### Results

| Metric | Result |
|---|---:|
| Exact Duplicate Rows | 0 |
| Duplicate Transaction IDs | 0 |
| Unique Customers | 25 |
| Remaining Duplicate Rows | 0 |

No duplicate records were found, so all original records were retained.

### Step 4: Column Management & Missing Value Handling

Standardized column names and arranged them in a logical order.

**Column naming example:**

```text
Before: Price Per Unit
After:  price_per_unit
```

#### Missing Value Handling Strategy

| Column | Method Used |
|---|---|
| Item | Filled with `Unknown` |
| Price Per Unit | Category-wise median |
| Quantity | Category-wise median |
| Total Spent | Price per unit × Quantity |
| Discount Applied | Filled with `Unknown` |

The category-wise median was used to fill missing numerical values based on their respective product categories.

**Result:** No missing values remained after cleaning.

### Step 5: Data Type Correction

Converted columns into appropriate data types.

| Column | Final Data Type |
|---|---|
| transaction_id | String |
| customer_id | String |
| transaction_date | DateTime |
| category | String |
| item | String |
| price_per_unit | Float |
| quantity | Float |
| total_spent | Float |
| payment_method | String |
| location | String |
| discount_applied | Category |

This improved the suitability of the dataset for further analysis.

### Step 6: Format Standardization

Standardized text-based columns to maintain consistency.

- Removed leading and trailing spaces.
- Removed repeated spaces from category names.
- Converted category names to title case.
- Converted item names to uppercase.
- Standardized payment methods and locations.
- Converted transaction and customer IDs to uppercase.

**Examples:**

| Before | After |
|---|---|
| digital wallet | Digital Wallet |
| online | Online |
| item_10_pat | ITEM_10_PAT |

### Step 7: Outlier Detection

Detected potential outliers using the Interquartile Range (IQR) method.

**IQR Formula:**

```text
IQR = Q3 - Q1

Lower Limit = Q1 - 1.5 × IQR
Upper Limit = Q3 + 1.5 × IQR
```

Numerical columns examined:

- Price Per Unit
- Quantity
- Total Spent

#### Outlier Detection Results

| Column | Lower Limit | Upper Limit | Outliers |
|---|---:|---:|---:|
| Price Per Unit | -13.0 | 59.0 | 0 |
| Quantity | -4.5 | 15.5 | 0 |
| Total Spent | -158.0 | 402.0 | 60 |

**Key Observation:** 60 potential outliers were identified in the `total_spent` column.

These records were retained because high transaction amounts may represent genuine customer purchases.

### Step 8: Final Data Validation

Performed final validation to ensure dataset quality.

- Verified final dataset dimensions.
- Checked remaining missing values.
- Checked duplicate rows.
- Checked duplicate transaction IDs.
- Verified corrected data types.
- Displayed the final cleaned dataset.

#### Final Validation Results

| Validation Check | Result |
|---|---:|
| Final Records | 12,575 |
| Final Columns | 11 |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Duplicate Transaction IDs | 0 |

### Step 9: Export Cleaned Dataset

Exported the cleaned dataset into CSV format using Pandas.

```python
df.to_csv("cleaned_retail_store_sales.csv", index=False)
```

**Output File:** `cleaned_retail_store_sales.csv`

The cleaned dataset was saved for further analysis and downstream applications.

## 7. Before vs After Cleaning

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Records | 12,575 | 12,575 |
| Total Columns | 11 | 11 |
| Missing Values | 7,229 | 0 |
| Duplicate Rows | 0 | 0 |
| Duplicate Transaction IDs | 0 | 0 |
| Column Naming | Original Format | Standardized |
| Data Types | Mixed | Corrected |

## 8. Key Findings

- Successfully handled all missing values.
- No duplicate rows or transaction IDs were detected.
- Standardized column names and categorical formats.
- Identified 60 potential outliers in total spending.
- Retained all original transaction records.
- Successfully exported the cleaned dataset.

## 9. Skills Acquired

- Data Cleaning and Preprocessing
- Missing Value Imputation
- Duplicate Detection
- Data Type Conversion
- Category-wise Median Imputation
- Text Standardization
- IQR-based Outlier Detection
- Data Validation
- CSV File Handling

## 10. How to Run the Project

### Step 1: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

### Step 2: Open the Notebook

Open `task_1.ipynb` using Jupyter Notebook or Google Colab.

### Step 3: Load the Dataset

Ensure that `retail_store_sales.csv` is available in the working directory and update the file path if required.

### Step 4: Execute the Notebook

Run all cells sequentially.

### Step 5: Download the Output

The cleaned dataset will be exported as:

`cleaned_retail_store_sales.csv`

## 11. Conclusion

This project successfully transformed a raw retail store sales dataset into a cleaned and structured dataset.

All missing values were handled, column names and formats were standardized, data types were corrected, and potential outliers were identified using the IQR method.

The final dataset contains 12,575 records and 11 columns and is ready for further exploratory data analysis and machine learning applications.

---

**Part of the SoftNexis Data Science Internship.**
