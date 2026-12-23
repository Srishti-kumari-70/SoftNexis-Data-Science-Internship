# Task 5 – Machine Learning Modeling

## SoftNexis Data Science Internship

---

## 📌 Project Overview

This project focuses on predicting Titanic passenger survival using machine learning classification algorithms. It covers data preprocessing, exploratory data analysis, feature engineering, model development, hyperparameter tuning and performance evaluation.

---

## 🎯 Project Objectives

- Predict passenger survival using machine learning.
- Compare Logistic Regression and Random Forest models.
- Improve model performance through hyperparameter tuning.
- Evaluate models using Accuracy and ROC-AUC.
- Identify important features influencing survival predictions.

---

## 📊 Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Titanic Dataset |
| Total Records | 887 |
| Target Variable | Survived |
| Problem Type | Binary Classification |
| Train-Test Split | 80:20 |
| Domain | Predictive Analytics |

---

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🔍 Project Workflow

### 1. Data Preprocessing
- Handled missing values.
- Encoded categorical variables.
- Prepared numerical and categorical features.

### 2. Exploratory Data Analysis (EDA)
- Analyzed passenger survival patterns.
- Examined relationships between passenger characteristics and survival.
- Performed correlation analysis.

### 3. Feature Engineering
- Created new features from existing passenger information.
- Selected relevant features for model training.

### 4. Model Development
- Implemented Logistic Regression.
- Implemented Random Forest Classifier.
- Used preprocessing pipelines for consistent data transformation.

### 5. Hyperparameter Tuning
- Applied GridSearchCV to optimize Random Forest.
- Used cross-validation to evaluate model performance.
- Compared model performance before and after tuning.

### 6. Model Evaluation
- Calculated Accuracy and ROC-AUC.
- Compared classification performance.
- Analyzed feature importance and overfitting.

---

## 📈 Results and Key Findings

### Model Performance Comparison

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 82.02% | 0.8716 |
| Random Forest | 74.72% | — |
| Tuned Random Forest | 79.21% | 0.8328 |

### 🏆 Best Performing Model

**Logistic Regression**

- **Best Accuracy:** 82.02%
- **ROC-AUC Score:** 0.8716

### Hyperparameter Tuning Results

- Random Forest accuracy before tuning: 74.72%
- Random Forest accuracy after tuning: 79.21%
- Accuracy improvement: 4.49 percentage points.

### Key Findings

- Logistic Regression achieved the highest test accuracy.
- Hyperparameter tuning improved Random Forest performance.
- Logistic Regression outperformed the tuned Random Forest model.
- Passenger characteristics were useful for survival prediction.
- A complex model does not always perform better than a simpler model.

---

## 📊 Visualizations

- Passenger Survival Distribution
- Feature Correlation Heatmap
- Model Performance Comparison
- Feature Importance Plot
- ROC Curve

---

## 💼 Business Insights

- Classification models can support risk prediction.
- Feature analysis helps identify factors associated with survival.
- Model comparison supports better algorithm selection.
- Hyperparameter tuning can improve predictive performance.

---

## 🧠 Key Learnings

- Developed an end-to-end machine learning pipeline.
- Applied data preprocessing and feature engineering.
- Implemented classification algorithms.
- Performed cross-validation and hyperparameter tuning.
- Evaluated models using Accuracy and ROC-AUC.
- Understood overfitting and model generalization.

---

## 📁 Project Structure

```text
Task-05-Machine-Learning-Modeling/
│
├── task_5.ipynb
├── dataset/
└── README.md
```

---

## 🚀 Future Improvements

- Experiment with XGBoost and other classification algorithms.
- Perform advanced feature engineering.
- Apply additional model validation techniques.
- Improve model generalization.

---

## 🏁 Conclusion

This project demonstrated an end-to-end machine learning classification workflow.

Logistic Regression achieved the best accuracy of **82.02%**, while Random Forest improved from 74.72% to 79.21% after hyperparameter tuning.

The project highlights the importance of preprocessing, feature engineering, model optimization and performance comparison in developing reliable machine learning models.

---

**Internship:** SoftNexis Data Science Internship

**Task:** 05 – Machine Learning Modeling
