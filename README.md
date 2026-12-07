# Final Project: Predicting Gasoline SUV Fuel Economy from Vehicle Specifications (2015–2025)

**Student Name:** Temitope S. Olugbemi  
**ctcLink ID:** 203862576  
**Instructor:** Dr. Uma Gajendragadkar  
**Course:** AI 240 / AAI 240, Programming Machine Learning  

---

## 1. Project Overview  

This project builds an end‑to‑end supervised pipeline to predict the **Combined Fuel Economy (Combined MPG)** of gasoline‑powered SUVs manufactured from 2015 to 2025. By analyzing engine parameters, drivetrains, transmission types, and vehicle size classes, the models estimate fuel efficiency without road testing.

---

## 2. Dataset & Download Link  

- **Dataset Name:** U.S. EPA Fuel Economy Data (2015–2025)  
- **Download Link:** [https://www.fueleconomy.gov/feg/download.shtml](https://www.fueleconomy.gov/feg/download.shtml)  
- **Size:** 3,954 rows × 26 columns  
- **File:** `data/gasoline_suv_2015_2025.csv`  
- **Target Variable:** Combined MPG (`comb08`)  
- **Train/Test Split:** 3,163 training rows / 791 test rows (80/20, `random_state=42`, split before preprocessing)

---

## 3. Machine Learning Algorithms Used  

1. **Gradient Boosting Regressor** – Best model (R² = 0.8756, RMSE = 1.6741 MPG, MAE = 1.1845 MPG)  
2. **Random Forest Regressor** – (R² = 0.8725, RMSE = 1.6949 MPG, MAE = 1.1213 MPG)  
3. **Ridge Regression** – (R² = 0.8054, RMSE = 2.0942 MPG, MAE = 1.5629 MPG)

---

## 4. Machine Learning & Python Libraries Used  

- **`scikit-learn`** – Pipeline construction, preprocessing (`SimpleImputer`, `OneHotEncoder`, `StandardScaler`), regression algorithms, and metrics (`r2_score`, `mean_squared_error`, `mean_absolute_error`).  
- **`pandas`** – Data manipulation and exploration.  
- **`numpy`** – Numerical operations and random seeding (`seed=42`).  
- **`matplotlib` & `seaborn`** – Exploratory visualizations and diagnostic plots.
