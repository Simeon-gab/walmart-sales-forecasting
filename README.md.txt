#  Walmart Sales Forecasting with Machine Learning  

##  Project Overview  
This project focuses on **forecasting weekly sales** across Walmart stores using **machine learning techniques**.  
The goal is to identify key factors driving sales and build a predictive model that supports **business decision-making**.  

---

##  Dataset  
We used the **Walmart Sales Forecasting Dataset**, which consists of:  
- **train.csv** → Historical weekly sales data.  
- **test.csv** → Data for forecasting future sales.  
- **stores.csv** → Store information (type, size, etc.).  
- **features.csv** → Additional features (CPI, unemployment, holidays, fuel prices).  

---

##  Methodology  

1. **Data Preprocessing**  
   - Merged train, test, stores, and features datasets.  
   - Handled missing values using mean imputation.  
   - Extracted **Year, Month, Week** from Date.  
   - Encoded categorical variables (e.g., Store Type).  

2. **Model Training & Evaluation**  
   - 📉 **Linear Regression** (Baseline) → RMSE ≈ 21,759  
   - 🌲 **Random Forest Regressor** → RMSE ≈ 8,322  
   - 🔥 **Gradient Boosting Regressor** → RMSE ≈ 7,666 ✅ *(best)*  

3. **Visualization & Insights**  
   - Actual vs Predicted Sales (validation set).  
   - Feature Importance Analysis.  
   - Store-level trend comparisons.  

---

## 📊 Results  
- **Gradient Boosting** achieved the best performance.  
- Sales are strongly influenced by: **Store, CPI, Fuel Price, Unemployment, and Holiday weeks**.  
- The model captured general sales patterns but underestimates sharp spikes.  

---

## 🚀 Next Steps  
- Hyperparameter tuning for Gradient Boosting.  
- Introduce time-series-specific features (lags, moving averages).  
- Explore advanced models (XGBoost, LightGBM, LSTMs).  

---

## 💻 Tech Stack  
- **Python** (pandas, numpy, scikit-learn, matplotlib, seaborn)  
- **Jupyter Notebook** for experimentation and visualization  

---

## 📁 Project Structure  
