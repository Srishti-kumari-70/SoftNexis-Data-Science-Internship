# Task 3 – Time Series Analysis and Forecasting

## SoftNexis Data Science Internship

---

## 📌 Project Overview

This project focuses on analyzing historical airline passenger data and forecasting future passenger demand using the SARIMA model.

---

## 🎯 Project Objectives

- Identify trends and seasonal patterns.
- Perform time series decomposition.
- Apply moving average techniques.
- Develop and evaluate a SARIMA forecasting model.
- Extract meaningful business insights.

---

## 📊 Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Air Passengers |
| Time Period | 1949–1960 |
| Total Observations | 144 |
| Frequency | Monthly |
| Target Variable | Number of Passengers |
| Domain | Airline Industry |

---

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

---

## 🔍 Project Workflow

### 1. Data Understanding and Preprocessing
- Loaded and inspected the dataset.
- Converted dates into datetime format.
- Prepared the time series index.

### 2. Exploratory Data Analysis (EDA)
- Visualized historical passenger traffic.
- Identified long-term trends and seasonal variations.

### 3. Time Series Decomposition
- **Trend:** Long-term growth in passenger demand.
- **Seasonality:** Recurring yearly patterns.
- **Residuals:** Unexplained variations.

### 4. Moving Average Analysis
- Applied 6-month and 12-month moving averages.
- Smoothed short-term fluctuations and identified underlying trends.

### 5. Model Development
- Split the dataset chronologically into training and testing sets.
- Implemented the SARIMA model.
- Generated monthly passenger forecasts.

### 6. Model Evaluation
- Compared actual and predicted values.
- Calculated Root Mean Squared Error (RMSE).
- Visualized forecasting performance.

---

## 📈 Results and Key Findings

### 1. Trend and Seasonal Analysis
- Passenger traffic showed a consistent upward trend.
- Passenger demand followed a recurring yearly seasonal pattern.
- Passenger traffic generally peaked during the middle months of the year.
- Seasonal fluctuations increased as passenger demand grew.

### 2. Moving Average Results
- Both moving averages helped smooth short-term fluctuations.
- The 12-month moving average provided a clearer representation of the long-term trend.

### 3. Model Performance

| Parameter | Result |
|---|---|
| Model | SARIMA |
| Non-seasonal Order | (2, 1, 1) |
| Seasonal Order | (1, 1, 1, 12) |
| Training Period | 1949–1959 |
| Testing Period | 1960 |
| Training Observations | 132 |
| Testing Observations | 12 |
| RMSE | 21.17 (Approx.) |

### 4. Performance Interpretation

The SARIMA model achieved an RMSE of approximately **21.17**, representing a root mean squared forecasting error of approximately 21,170 passengers.

**Limitation:** The model produced a convergence warning, indicating that further parameter optimization and validation are required.

---

## 💼 Business Insights

- Helps airlines understand seasonal passenger demand.
- Supports flight scheduling and capacity planning.
- Improves resource allocation during peak travel periods.
- Supports future demand forecasting.

---

## 📊 Visualizations

- Historical Passenger Trend Plot
- Time Series Decomposition Plot
- 6-Month and 12-Month Moving Average Plots
- Actual vs. Predicted Passenger Demand Plot

---

## 🧠 Key Learnings

- Understanding time series trends and seasonality.
- Implementing time series decomposition.
- Applying moving average techniques.
- Developing and evaluating SARIMA models.
- Understanding chronological data splitting and model optimization.

---

## 📁 Project Structure

```text
Task-03-Time-Series-Analysis/
│
├── task_3.ipynb
├── dataset/
└── README.md
```

---

## 🚀 Future Improvements

- Optimize SARIMA model parameters.
- Perform residual diagnostics and time series cross-validation.
- Compare alternative forecasting models.

---

## 🏁 Conclusion

This project demonstrated the application of Time Series Analysis and SARIMA forecasting on historical airline passenger data.

The analysis identified long-term growth and recurring seasonal patterns. The model achieved an RMSE of approximately 21.17, providing a baseline for future forecasting, with opportunities for further optimization.

---

**Internship:** SoftNexis Data Science Internship

**Task:** 03 – Time Series Analysis and Forecasting

