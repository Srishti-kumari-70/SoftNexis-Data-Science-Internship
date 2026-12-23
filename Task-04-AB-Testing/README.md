# Task 4 – A/B Testing and Hypothesis Testing

## SoftNexis Data Science Internship

---

## 📌 Project Overview

This project compares the performance of an old and a new e-commerce landing page using statistical hypothesis testing to determine whether the new page improves conversion rates.

---

## 🎯 Project Objectives

- Compare conversion rates between control and treatment groups.
- Test the statistical significance of the new landing page.
- Measure conversion uplift and business impact.
- Provide data-driven recommendations.

---

## 📊 Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Kaggle A/B Testing Dataset |
| Original Records | 72,248 |
| Cleaned Records | 72,247 |
| Features | 12 |
| Domain | E-commerce |

---

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

---

## 🔍 Project Workflow

### 1. Data Cleaning and Preprocessing
- Inspected the dataset and handled data quality issues.
- Prepared control and treatment groups for analysis.

### 2. Exploratory Data Analysis
- Analyzed conversion rates, revenue and customer behaviour.
- Compared performance across both groups.

### 3. Hypothesis Testing
- Defined null and alternative hypotheses.
- Applied a two-proportion Z-test to compare conversion rates.

### 4. Statistical Analysis
- Calculated confidence intervals and conversion uplift.
- Performed Chi-square and independent t-tests.
- Examined statistical power and group randomization.

---

## 📈 Results and Key Findings

| Metric | Control | Treatment |
|---|---:|---:|
| Total Visitors | 36,115 | 36,132 |
| Conversions | 4,302 | 6,411 |
| Conversion Rate | 11.91% | 17.74% |
| Revenue per Visitor | 4.47 | 6.75 |

### Hypothesis Testing Results

| Parameter | Result |
|---|---|
| Statistical Test | Two-proportion Z-test |
| P-value | 4.54 × 10⁻¹⁰⁸ |
| Absolute Uplift | 5.83 percentage points |
| Relative Uplift | 48.95% |
| Decision | Reject Null Hypothesis |

### Performance Interpretation

- The new landing page achieved a significantly higher conversion rate.
- The treatment group generated higher revenue per visitor.
- The extremely small p-value provides strong evidence against the null hypothesis.

---

## 💼 Business Insights

- The new landing page shows strong potential for improving conversions.
- Higher revenue per visitor supports the business case for adoption.
- A phased rollout with continued performance monitoring is recommended.

---

## 📊 Visualizations

- Control vs. Treatment Conversion Rates
- Revenue Comparison
- Conversion Distribution
- Customer Behaviour Analysis

---

## 🧠 Key Learnings

- Applied statistical hypothesis testing to a real-world business problem.
- Understood p-values, confidence intervals and statistical significance.
- Measured absolute and relative conversion uplift.
- Developed data-driven business recommendations.

---

## 📁 Project Structure

```text
Task-04-AB-Testing/
│
├── task_4.ipynb
├── dataset/
└── README.md
```

---

## 🏁 Conclusion

The new landing page demonstrated a statistically significant improvement in conversion rate, increasing from 11.91% to 17.74%.

The analysis provides strong evidence in favour of the new landing page and demonstrates the practical value of A/B testing in business decision-making.

---

**Internship:** SoftNexis Data Science Internship

**Task:** 04 – A/B Testing and Hypothesis Testing
