# 📊 Multivariate Regression Analysis on Advertisement Click Rate

This project demonstrates how **multivariate linear regression (OLS)** can be applied to analyze **user engagement in digital marketing** using Python.

---

## 🚀 Project Objective
To study how **Advertisement Type** and **Gender** together influence **Click Rate**, instead of analyzing each factor independently.

---

## 🧠 Key Concepts Used
- Multivariate Linear Regression
- Ordinary Least Squares (OLS)
- Statistical Interpretation (R², p-values, coefficients)
- Marketing Analytics

---

## 📂 Dataset Overview
| Feature | Description |
|-------|------------|
| Ad_Type | Encoded advertisement category |
| Gender | 0 = Female, 1 = Male |
| Click_Rate | Number of clicks |

> ⚠️ Dataset size is intentionally small for **academic & interview demonstration**.

---

## 🧪 Methodology
- Built an OLS regression model using **Statsmodels**
- Added constant term to handle intercept
- Analyzed:
  - Coefficients
  - R-squared & Adjusted R-squared
  - p-values
  - Model diagnostics

---

## 📈 Key Results
- **R² ≈ 0.75** → Strong explanatory power
- **Ad_Type coefficient:** Negative → Some ad types reduce engagement 📉
- **Gender coefficient:** Positive → Higher click rate among male users 📈
- Variables are **not statistically significant** due to limited sample size

---

## 🧠 Why This Project is Important (Interview POV)
✅ Shows understanding of **multivariate analysis**  
✅ Demonstrates **real-world marketing analytics use case**  
✅ Strong grip on **model interpretation**, not just coding  
✅ Clearly explains **limitations & future improvements**

---

## 🛠️ Tools & Libraries
- Python 🐍
- Pandas
- Statsmodels

---

## 🔮 Future Improvements
- Larger real-world dataset
- Categorical encoding (dummy variables)
- Interaction terms
- ML models (Random Forest, XGBoost)

---

## 🎯 Interview One-Liner
> *"This project shows how multiple factors jointly affect user behavior using statistical modeling, not just predictions."*

---

## 📌 Author
**Mohammad Sarfraz Khan**  
Data Science | Analytics 
---

⭐ If you find this useful, feel free to star the repo!
