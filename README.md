# SoftNexis – Data Science Internship

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Data Science](https://img.shields.io/badge/Data%20Science-Internship-green)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-orange)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-yellow)

## Internship Overview

This repository contains five practical data science projects completed during the SoftNexis Data Science Internship.

The internship covers the complete data science workflow, starting from raw data cleaning and exploratory data analysis to statistical hypothesis testing, time series forecasting, and machine learning model development.

Each task focuses on applying Python programming, statistical techniques, data visualization, and machine learning algorithms to solve practical data-driven problems.

---

## Table of Contents

- [Repository Structure](#repository-structure)
- [Task 1: Data Cleaning & Preprocessing](#task-1-data-cleaning--preprocessing)
- [Task 2: Exploratory Data Analysis](#task-2-exploratory-data-analysis)
- [Task 3: Time Series Analysis](#task-3-time-series-analysis)
- [Task 4: A/B Testing](#task-4-ab-testing--hypothesis-testing)
- [Task 5: Machine Learning Modeling](#task-5-machine-learning-modeling)
- [Tools and Technologies](#tools-and-technologies)
- [Skills Acquired](#skills-acquired)
- [Installation and Execution](#installation-and-execution)
- [Conclusion](#conclusion)

---

## Repository Structure

```text
SoftNexis-Data-Science-Internship/
│
├── Task-01-Data-Cleaning/
│   ├── README.md
│   ├── task_1.ipynb
│   ├── retail_store_sales.csv
│   └── cleaned_retail_store_sales.csv
│
├── Task-02-EDA/
│   ├── README.md
│   ├── EDA_Report.md
│   └── task_2.ipynb
│
├── Task-03-Time-Series-Analysis/
│   ├── README.md
│   ├── Task_3 (1).ipynb
│   └── airline-passengers.csv
│
├── Task-04-AB-Testing/
│   ├── README.md
│   └── task_4.ipynb
│
├── Task-05-Machine-Learning-Modeling/
│   ├── README.md
│   └── task_5.ipynb
│
└── README.md
```

---

# Task 1: Data Cleaning & Preprocessing

## Objective

To clean and preprocess a raw retail store sales dataset by handling missing values, duplicate records, inconsistent data formats, incorrect data types, and potential outliers.

## Dataset

**Retail Store Sales Dataset**

The dataset contains retail transaction information, including:

- Transaction ID
- Customer ID
- Transaction Date
- Product Category
- Item Name
- Price per Unit
- Quantity
- Total Amount Spent
- Payment Method
- Location
- Discount Applied

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Steps Performed

### Step 1: Import Libraries and Load Dataset

- Imported required Python libraries.
- Loaded the retail store sales CSV file.
- Displayed the initial dataset records.

### Step 2: Initial Data Inspection

- Examined dataset structure and dimensions.
- Checked data types.
- Generated statistical summaries.
- Identified missing values.

### Step 3: Deduplication

- Checked exact duplicate rows.
- Identified duplicate transaction IDs.
- Removed duplicate records.
- Validated the dataset after deduplication.

### Step 4: Column Management and Missing Value Handling

- Standardized column names.
- Arranged columns in a logical order.
- Replaced missing item names with `Unknown`.
- Used category-wise median values to fill missing prices and quantities.
- Calculated missing total spending using price and quantity.
- Preserved unknown discount information.

### Step 5: Data Type Correction

- Converted transaction dates into datetime format.
- Corrected numerical data types.
- Standardized categorical data types.

### Step 6: Format Standardization

- Removed unnecessary spaces.
- Standardized category and item names.
- Improved consistency across text-based columns.

### Step 7: Outlier Detection

- Applied the Interquartile Range (IQR) method.
- Calculated Q1, Q3, and IQR.
- Identified potential outliers in numerical columns.
- Examined price, quantity, and total spending values.

### Step 8: Final Data Validation

- Verified missing values.
- Checked remaining duplicate records.
- Validated transaction IDs.
- Examined final dataset structure.

### Step 9: Export Cleaned Dataset

- Exported the processed dataset into CSV format.
- Saved the cleaned dataset as `cleaned_retail_store_sales.csv`.

## Key Outcomes

- Improved dataset consistency and usability.
- Handled missing values using appropriate techniques.
- Removed exact duplicate records.
- Identified potential numerical outliers.
- Prepared a structured dataset for further analysis.

## Conclusion

The project demonstrated the importance of data cleaning and preprocessing in preparing reliable datasets for exploratory analysis and machine learning.

---

# Task 2: Exploratory Data Analysis (EDA)

## Objective

To explore the Bike Sharing Dataset and identify rental patterns, statistical distributions, relationships between variables, and potential outliers.

## Dataset

**Bike Sharing Dataset**

The dataset contains hourly bike rental information along with weather, seasonal, and calendar-related variables.

### Important Features

- Date
- Season
- Hour
- Holiday
- Weekday
- Working Day
- Weather Condition
- Temperature
- Humidity
- Windspeed
- Casual Rentals
- Registered Rentals
- Total Rentals

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Steps Performed

### Step 1: Import Libraries and Load Dataset

- Imported data analysis and visualization libraries.
- Loaded the Bike Sharing Dataset.
- Configured the visualization style.

### Step 2: Initial Data Inspection

- Examined dataset dimensions.
- Displayed the first and last five records.
- Checked data types and missing values.

### Step 3: Summary Statistics

- Generated descriptive statistics.
- Examined numerical and categorical features.
- Analyzed unique values and feature distributions.

### Step 4: Data Cleaning and Preprocessing

- Converted the date column into datetime format.
- Converted relevant columns into categorical data types.
- Mapped season codes to season names.
- Mapped weather codes to readable weather descriptions.
- Verified missing values.

### Step 5: Distribution Analysis

- Analyzed the distribution of total bike rentals.
- Used histograms and density curves.
- Examined numerical feature distributions.

### Step 6: Correlation and Relationship Analysis

- Calculated correlations between numerical variables.
- Created a correlation heatmap.
- Examined relationships between weather conditions and rental demand.

### Step 7: Skewness and Kurtosis

- Calculated skewness to understand distribution asymmetry.
- Calculated kurtosis to examine distribution tails.
- Compared statistical properties across numerical features.

### Step 8: Outlier Detection

Used two statistical methods:

- Interquartile Range (IQR)
- Z-Score Method

Potential outliers were identified in total bike rentals.

### Step 9: Advanced Visualization

- Analyzed hourly rental patterns across seasons using FacetGrid.
- Compared multiple numerical features using pairplots.
- Examined relationships between weather and rental demand.

## Key Outcomes

- Explored hourly and seasonal rental patterns.
- Examined relationships between weather conditions and bike demand.
- Identified statistical distributions and potential outliers.
- Developed visual insights into casual and registered rentals.

## Conclusion

Exploratory Data Analysis helped understand the structure, distributions, relationships, and rental patterns within the Bike Sharing Dataset.

The analysis provides a foundation for developing bike rental demand prediction models.

---

# Task 3: Time Series Analysis

## Objective

To analyze airline passenger data, identify trends and seasonal patterns, and forecast future passenger demand using time series forecasting techniques.

## Dataset

**Air Passengers Dataset (1949–1960)**

| Attribute | Description |
|---|---|
| Total Records | 144 |
| Frequency | Monthly |
| Start Date | January 1949 |
| End Date | December 1960 |
| Target Variable | Passengers |

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

## Steps Performed

### Step 1: Import Libraries and Load Dataset

- Imported required time series libraries.
- Loaded the airline passenger dataset.
- Converted the date information into a time-based index.

### Step 2: Time Series Visualization

- Plotted monthly airline passenger numbers.
- Examined long-term growth and recurring fluctuations.

### Step 3: Trend and Seasonality Decomposition

Applied multiplicative seasonal decomposition to identify:

- Observed values
- Trend
- Seasonal component
- Residual component

### Step 4: Moving Average Analysis

Calculated and visualized:

- 6-month moving average
- 12-month moving average

Moving averages helped smooth short-term fluctuations and identify the underlying trend.

### Step 5: Train-Test Split

Divided the dataset chronologically.

| Dataset | Time Period |
|---|---|
| Training | 1949–1959 |
| Testing | 1960 |

### Step 6: SARIMA Model Building

Developed a Seasonal ARIMA model.

**Model Configuration**

| Parameter | Value |
|---|---|
| Model | SARIMA |
| ARIMA Order | (2, 1, 1) |
| Seasonal Order | (1, 1, 1, 12) |
| Seasonal Period | 12 months |

### Step 7: Passenger Forecasting

- Generated forecasts for the next 12 months.
- Predicted passenger numbers for 1960.

### Step 8: Actual vs Predicted Comparison

- Visualized actual and predicted passenger numbers.
- Evaluated forecasting performance using Root Mean Squared Error (RMSE).

## Model Performance

| Metric | Result |
|---|---|
| Forecast Horizon | 12 Months |
| RMSE | Approximately 21.17 |

**Model Limitation:** The model generated a convergence warning during fitting. Therefore, forecasting performance should be interpreted with caution.

## Key Findings

- Passenger numbers showed an increasing long-term trend.
- Yearly seasonal patterns were observed.
- Moving averages helped identify underlying trends.
- The SARIMA model generated monthly forecasts for 1960.

## Conclusion

This project demonstrated how time series analysis and seasonal forecasting can help identify passenger demand patterns and support airline planning and resource management.

---

# Task 4: A/B Testing & Hypothesis Testing

## Objective

To compare the performance of an old and a new e-commerce landing page using statistical hypothesis testing.

## Dataset

**Kaggle A/B Testing Dataset**

| Attribute | Value |
|---|---:|
| Original Records | 72,248 |
| Cleaned Records | 72,247 |
| Original Features | 12 |
| Control Users | 36,115 |
| Treatment Users | 36,132 |

## Tools and Libraries

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Google Colab

## Steps Performed

### Step 1: Dataset Loading and Initial Inspection

- Loaded the A/B testing dataset.
- Examined dataset dimensions, columns, and initial records.

### Step 2: Data Quality and Randomization Check

- Checked missing values.
- Identified duplicate records and user IDs.
- Examined group distribution.
- Verified landing page and group mapping.
- Checked conversion values.

### Step 3: Inspect Missing Record

- Identified rows containing missing values.
- Examined the incomplete record.

### Step 4: Remove Incomplete Record

- Removed the incomplete row.
- Verified the cleaned dataset.
- Confirmed that no missing values remained.

### Step 5: Calculate Conversion Rate

Calculated total users, total conversions, and conversion rates for both groups.

| Group | Total Users | Conversions | Conversion Rate |
|---|---:|---:|---:|
| Control | 36,115 | 4,302 | 11.91% |
| Treatment | 36,132 | 6,411 | 17.74% |

### Step 6: Hypothesis Formulation

**Null Hypothesis (H₀):**

The treatment conversion rate is less than or equal to the control conversion rate.

**Alternative Hypothesis (H₁):**

The treatment conversion rate is greater than the control conversion rate.

### Step 7: Two-Proportion Z-Test

- Compared conversion rates between the two groups.
- Calculated the Z-statistic and p-value.
- Evaluated statistical significance.

### Step 8: Confidence Interval Calculation

Calculated 95% confidence intervals for both groups.

| Group | 95% Confidence Interval |
|---|---|
| Control | 11.58%–12.25% |
| Treatment | 17.35%–18.14% |

### Step 9: Confidence Interval Visualization

- Visualized conversion rates with confidence intervals.
- Compared uncertainty across both groups.

### Step 10: Chi-Square Test

- Examined the association between device type and conversion.
- Found no statistically significant association at the 5% significance level.

### Step 11: Independent T-Test

- Compared average session duration between the control and treatment groups.
- Found no statistically significant difference.

### Step 12: Statistical Power Analysis

- Calculated the observed effect size.
- Evaluated sample size requirements.
- Found that the available sample size was sufficient for the observed effect.

### Step 13: Randomization Check

Examined group balance across:

- Gender
- Device Type
- Location

No statistically significant imbalance was detected in the examined variables.

### Step 14: Final Business Report

- Calculated absolute conversion uplift.
- Calculated relative conversion uplift.
- Compared revenue per visitor.
- Developed a business recommendation.

## Key Results

| Metric | Result |
|---|---:|
| Old Page Conversion Rate | 11.91% |
| New Page Conversion Rate | 17.74% |
| Absolute Conversion Uplift | 5.83 percentage points |
| Relative Conversion Uplift | 48.95% |
| Z-Test P-Value | 4.54 × 10⁻¹⁰⁸ |
| Old Page Revenue per Visitor | 4.47 |
| New Page Revenue per Visitor | 6.75 |

## Business Recommendation

The new landing page achieved a statistically significant improvement in conversion rate.

The results support rolling out the new landing page while continuing to monitor conversion rates, revenue, and performance across different devices.

## Conclusion

This project demonstrated the practical application of statistical hypothesis testing, confidence intervals, power analysis, and business decision-making using A/B testing.

---

# Task 5: Machine Learning Modeling

## Objective

To develop and evaluate machine learning classification models for predicting whether a Titanic passenger survived based on passenger characteristics.

## Dataset

**Titanic Passenger Dataset**

| Attribute | Value |
|---|---|
| Total Records | 887 |
| Original Columns | 8 |
| Target Variable | Survived |
| Problem Type | Binary Classification |
| Training Split | 80% |
| Testing Split | 20% |

### Target Variable

- `0` – Passenger did not survive.
- `1` – Passenger survived.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Algorithms

- Logistic Regression
- Random Forest Classifier

## Steps Performed

### Step 1: Dataset Loading and Understanding

- Loaded the Titanic dataset.
- Examined dataset structure and dimensions.
- Checked missing values and feature information.

### Step 2: Feature Engineering and Preprocessing

Created additional features to improve passenger survival prediction.

| Feature | Description |
|---|---|
| FamilySize | Total number of family members aboard, including the passenger |
| IsAlone | Indicates whether the passenger travelled alone |
| Title | Extracted from the passenger's name |

Preprocessing included:

- Numerical missing value imputation using the median.
- Categorical missing value imputation using the most frequent value.
- Numerical feature scaling using StandardScaler.
- Categorical feature encoding using OneHotEncoder.
- Combining preprocessing operations using ColumnTransformer and Pipeline.

### Step 3: Train-Test Split

- Divided the dataset into 80% training and 20% testing data.
- Used stratified splitting to preserve target class distribution.
- Set a fixed random state for reproducibility.

### Step 4: Model Training

Trained two classification algorithms:

1. Logistic Regression
2. Random Forest Classifier

Both models were trained using machine learning pipelines.

### Step 5: Model Evaluation

Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score
- Classification Report

Additional evaluation included:

- Rare title grouping.
- Confusion matrix visualization.
- ROC-AUC comparison.
- Model performance comparison.

### Step 6: Feature Importance Analysis

Analyzed the Random Forest model to identify influential predictive features.

Important features included:

- Fare
- Age
- Passenger Title
- Sex
- Passenger Class

### Step 7: Overfitting Detection

- Compared training and testing accuracy.
- Examined the performance gap between training and testing datasets.
- Identified potential overfitting.

### Step 8: Cross-Validation

- Applied 5-fold cross-validation.
- Evaluated model performance across multiple training subsets.
- Examined model stability.

### Step 9: Hyperparameter Tuning

Optimized the Random Forest model using GridSearchCV.

Parameters explored:

- Number of estimators
- Maximum tree depth
- Minimum samples split
- Minimum samples leaf

The tuning process used 5-fold cross-validation and F1-Score as the scoring metric.

### Step 10: Tuned Random Forest Evaluation

- Evaluated the optimized Random Forest model.
- Calculated classification performance metrics.
- Compared predictions against the testing dataset.

### Step 11: Final Model Comparison

Compared Logistic Regression, the original Random Forest, and the tuned Random Forest model.

### Step 12: Overfitting Analysis After Tuning

- Compared training and testing accuracy before and after tuning.
- Examined whether hyperparameter tuning reduced the generalization gap.

## Model Performance

| Model | Test Accuracy |
|---|---:|
| Logistic Regression | 82.02% |
| Original Random Forest | 74.72% |
| Tuned Random Forest | 79.21% |

### Best Performing Model

**Logistic Regression**

- Accuracy: 82.02%
- ROC-AUC Score: 0.8716

## Key Findings

- Logistic Regression achieved the highest test accuracy.
- Hyperparameter tuning improved Random Forest accuracy.
- Feature engineering provided additional passenger information.
- Cross-validation helped evaluate model stability.
- Overfitting analysis helped assess model generalization.

## Conclusion

A complete machine learning classification pipeline was developed for Titanic passenger survival prediction.

Logistic Regression was selected as the best-performing model based on its overall test-set performance.

The project provided practical experience in feature engineering, preprocessing, classification, model evaluation, cross-validation, hyperparameter tuning, and model interpretation.

---

# Tools and Technologies

| Category | Tools and Libraries |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy, Statsmodels |
| Machine Learning | Scikit-learn |
| Time Series Forecasting | SARIMA |
| Model Optimization | GridSearchCV |
| Development Environment | Google Colab, Jupyter Notebook |
| Version Control | Git, GitHub |

---

# Skills Acquired

## Data Cleaning and Preprocessing

- Missing value handling
- Duplicate record removal
- Data type correction
- Format standardization
- Outlier detection
- Data validation

## Exploratory Data Analysis

- Descriptive statistics
- Correlation analysis
- Distribution analysis
- Skewness and kurtosis
- Advanced data visualization

## Time Series Analysis

- Trend identification
- Seasonal decomposition
- Moving averages
- SARIMA forecasting
- RMSE evaluation

## Statistical Analysis

- A/B testing
- Hypothesis testing
- Two-proportion Z-test
- Chi-square test
- Independent T-test
- Confidence intervals
- Statistical power analysis

## Machine Learning

- Feature engineering
- Feature selection
- Classification algorithms
- Data preprocessing pipelines
- Model evaluation
- Cross-validation
- Hyperparameter tuning
- Overfitting analysis
- Feature importance

---

# Installation and Execution

## Prerequisites

- Python 3.x
- Jupyter Notebook or Google Colab
- Required Python libraries

## Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn jupyter
```

## Clone the Repository

```bash
git clone https://github.com/Srishti-kumari-70/SoftNexis-Data-Science-Internship.git
```

## Open the Project

```bash
cd SoftNexis-Data-Science-Internship
```

## Run the Notebooks

1. Open the required task folder.
2. Open the corresponding Jupyter Notebook.
3. Ensure the required dataset is available.
4. Install the necessary libraries.
5. Run the notebook cells sequentially.

Alternatively, upload the notebooks to Google Colab and execute them directly.

---

# Conclusion

The SoftNexis Data Science Internship provided hands-on experience across five major areas of data science.

The internship progressed from raw data cleaning and exploratory analysis to statistical experimentation, time series forecasting, and machine learning model development.

These projects strengthened practical knowledge of Python, statistical methods, data visualization, predictive modeling, and data-driven business decision-making.

---

## Author

**Srishti Kumari**

B.Tech – Computer Science and Engineering (Artificial Intelligence & Machine Learning)

Dr. B. C. Roy Engineering College, Durgapur

---

## Acknowledgement

I would like to thank SoftNexis for providing the opportunity to gain practical experience in data science and machine learning through this internship.

---

*Thank you for visiting this repository.*
