# Blinkit Sales Forecasting & Performance Analysis (Python, Power BI & ML)

## 📍 Project Overview
This project performs an end-to-end analysis of Blinkit (formerly Grofers) retail sales data to understand business performance, explore key contributing factors, and build predictive models to forecast sales.  
Using **Python (in Google Colab)**, **Machine Learning**, and **Power BI dashboards**, this project provides insights to support business decision-making and profitability improvement.

---

## 🎯 Objectives
- Analyze sales performance and customer ratings using key KPIs
- Understand how product attributes and outlet characteristics affect total sales
- Build Machine Learning models to predict future sales
- Evaluate models and optimize performance using feature engineering and hyperparameter tuning

---

## 📊 Key KPIs
| KPI | Description |
|-----|------------|
| Total Sales | Final revenue generated |
| Average Sales | Revenue per selling unit |
| Number of Items | Count of unique item types |
| Average Rating | Customer satisfaction score |

---

## 📈 Visual Dashboard Insights (Power BI / Python)
| Analysis | Key Insight | Visualization |
|----------|--------------|----------------|
| Sales by Fat Content | Effect of fat level on sales | Donut chart |
| Sales by Item Type | Best-selling categories | Bar chart |
| Sales by Outlet Size & Type | Outlet performance comparison | Pie + Stacked chart |
| Sales by Location | Tier-wise customer preference | Bar chart |
| Sales by Establishment Year | Outlet age vs sales | Line chart |

---

## 🤖 Machine Learning Models
| Model | R² Score | Description |
|--------|-------------|-------------|
| Linear Regression | Baseline ML model | Poor handling of complex patterns |
| Random Forest Regressor | Highest accuracy | Best performing model |
| Tuned Random Forest | Optimized using RandomizedSearchCV | Better generalization |

---

## 🧠 ML Workflow
Data Cleaning → Feature Encoding → Train-Test Split →
Model Training → Hyperparameter Tuning →
Feature Importance → Residual Analysis → Prediction

---

## 📌 Steps Implemented
- Missing value handling with **SimpleImputer**
- One-Hot Encoding for categorical features
- Random Forest model training & evaluation
- Hyperparameter tuning using **RandomizedSearchCV**
- Prediction on new sample input
- Feature importance analysis

---

## 🔮 Sample Prediction Output
```python
Predicted Sales for new item: 178.62
🛠 Tech Stack Used

Python, Google Colab

Pandas, NumPy, Matplotlib, Seaborn

Scikit-Learn, Random Forest, Linear Regression

Power BI

Excel / CSV
🌟 Key Outcomes

Identified factors that most influence sales:

Outlet Type, Size, Location & Item Type

Built ML model with strong prediction performance using Random Forest

Created dashboard for real-time sales monitoring & decision support
📢 Future Enhancements

Deep learning based forecasting (LSTM / Prophet model)

Improve deployment by building a Flask / Streamlit web app

Real-time sales prediction API
