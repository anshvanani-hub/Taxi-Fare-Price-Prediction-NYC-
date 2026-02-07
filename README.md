🚕 NYC Taxi Fare Price Prediction
📌 Project Snapshot

Goal: Predict NYC taxi fares using trip and geographic data.
Type: End-to-End Machine Learning Regression Project
Focus Areas: Data Cleaning · Feature Engineering · Modeling · Insights

This project transforms raw NYC taxi trip data into a predictive model that estimates fare amounts based on pickup/drop-off locations, passenger count, and trip distance.

🧠 Why This Project Matters

Accurate fare prediction supports:

Transparent pricing for riders

Revenue forecasting for transportation platforms

Operational and route-level analytics

This project answers:

Can we reliably predict taxi fares using trip-level and geographic features?

📊 Dataset Overview

Source: NYC Taxi Fare Prediction (Kaggle)

Rows: Large-scale historical trip records

Target Variable: fare_amount

Key Features
Category	Features
Location	Pickup & Drop-off Latitude / Longitude
Trip Info	Passenger Count
Engineered	Trip Distance (Haversine Formula)
🧹 Data Cleaning & Preparation

The raw dataset was cleaned to ensure modeling accuracy:

Removed trips with negative or zero fares

Filtered invalid passenger counts

Excluded geographic outliers outside NYC boundaries

Handled missing and extreme values

🔑 Result: A high-quality dataset suitable for regression modeling

🔍 Exploratory Data Insights

📈 Fare vs Distance

Strong positive correlation — longer trips result in higher fares

👥 Passenger Trends

Most trips involve 1–2 passengers

Passenger count has minimal impact beyond this range

🗺️ Geographic Patterns

Dense clustering of trips within central NYC zones

Key Insight: Distance is the strongest predictor of taxi fare

🤖 Machine Learning Model

Model: Random Forest Regressor

Library: scikit-learn

Why Random Forest?

Handles non-linear relationships effectively

Robust to noisy, real-world data

Strong performance without heavy tuning

📈 Model Results

Accurate predictions for short and mid-range trips

Slight performance drop for extreme outliers (expected)

Model generalizes well across typical NYC taxi scenarios

📌 Most Influential Feature: Trip Distance

🛠️ Tech Stack

Languages & Libraries
Python · Pandas · NumPy · Scikit-learn

Visualization
Matplotlib · Seaborn

Environment
Jupyter Notebook

🚀 Key Takeaways

Feature engineering dramatically improves model performance

Geographic data can be converted into powerful numerical features

Ensemble models excel in real-world pricing problems

End-to-end ML pipelines are critical for production analytics

🔮 Future Enhancements

Compare with Linear Regression & Gradient Boosting

Hyperparameter tuning

Feature importance visualization

Deploy as a lightweight web app or API

👤 Author

Ansh Vanani
Data Analyst | Analytics & Data Engineering
📍 Long Beach, CA

📫 Email: anshvanani@outlook.com
🔗 LinkedIn: https://linkedin.com/in/Anshvanani

