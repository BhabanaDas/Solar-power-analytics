## ☀️ Solar Power Generation & Predictive Analytics Dashboard

An end-to-end Machine Learning and Business Intelligence solution designed to forecast AC power generation, monitor inverter health, and track real-time meteorological impacts on solar grids.

![Dashboard Preview](https://drive.google.com/file/d/1jhf7q56J3ABv1iE2dU4UxBtdJVP9HiPG/view?usp=sharing)

---

##📌 Project Overview
Solar energy output fluctuates significantly due to weather variations and hardware performance. This project integrates operational inverter logs with meteorological sensor data to:
1. Predict AC power output using dynamic feature engineering and Machine Learning.
2. Provide interactive operational analytics for plant engineers via a custom Power BI dashboard.

---

##🛠️ Tech Stack & Tools
 **Data Processing & ML:** Altair AI Studio / Python (Pandas, Scikit-Learn)
 **Model:** Random Forest Regressor
 **Business Intelligence:** Power BI Desktop
 **Data Modeling:** DAX, Time-Series Granularity Optimization, Custom Star Schema

---

##📊 Key Dashboard Features
 **Time-Series ML Tracking:** Real-time visual comparison between actual AC power generated (`AC_POWER`) and predicted power output (`prediction(AC_POWER)`).
**Hardware Breakdown:** Inverter-level performance visualization (`SOURCE_KEY`) identifying yield anomalies and underperforming units.
 **KPI Ribbon:** Top-level executive metrics for Average Solar Irradiance, Total AC Energy Output, and Average Ambient Temperature.
 **Interactive Slicers:** Date-range selection and Inverter ID toggles for granular diagnostic analysis.

---

## 🔬 Machine Learning Pipeline
1. **Data Ingestion & Cleaning:** Handled missing values, timestamps, and normalized sensor attributes.
2. **Feature Engineering:** Calculated solar yield trends and mapped ambient/module temperatures.
3. **Model Training:** Trained a **Random Forest Regressor** to model non-linear solar radiation behavior.
4. **Validation:** Evaluated performance using RMSE and MAE, achieving tight convergence with actual generation curves.

---


========================================================================
