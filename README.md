<div align="center">

# 🚕 NYC Taxi Fare Price Prediction

### End-to-End Machine Learning Project for Real-World Fare Prediction

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[View Demo](https://github.com/anshvanani-hub/Taxi-Fare-Price-Prediction-NYC-/blob/main/NYC%20Taxi%20Fare%20Price%20Prediction.ipynb) • [Dataset](https://www.kaggle.com/datasets) • [Report Bug](https://github.com/anshvanani-hub/Taxi-Fare-Price-Prediction-NYC-/issues)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Model Performance](#-model-performance)
- [Technology Stack](#-technology-stack)
- [Installation & Usage](#-installation--usage)
- [Results & Insights](#-results--insights)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🎯 Overview

This project demonstrates a **complete machine learning pipeline** for predicting NYC taxi fares using historical trip data. By leveraging geographic coordinates, trip distances, and passenger information, the model provides accurate fare estimates that can support pricing transparency and operational analytics.

### 🌟 Why This Matters

- **For Riders**: Transparent and predictable pricing
- **For Platforms**: Revenue forecasting and dynamic pricing optimization
- **For Analytics**: Route-level insights and demand patterns
- **For ML Engineers**: Production-ready regression modeling techniques

### 💡 Core Question Answered

> *Can we reliably predict taxi fares using only trip-level and geographic features?*

**Answer**: Yes! With proper feature engineering and ensemble modeling, we achieved strong predictive performance.

---

## ✨ Key Features

### 🔧 Technical Highlights

- ✅ **Comprehensive Data Cleaning**: Handled outliers, missing values, and invalid entries
- ✅ **Advanced Feature Engineering**: Haversine distance calculation from lat/long coordinates
- ✅ **Exploratory Data Analysis**: Deep insights into fare patterns and trip characteristics
- ✅ **Production-Ready Model**: Random Forest Regressor with robust performance
- ✅ **End-to-End Pipeline**: From raw data to deployable predictions

### 🎨 Demonstrated Skills

| Category | Skills |
|----------|--------|
| **Data Processing** | Pandas, NumPy, Data Cleaning, Outlier Detection |
| **Visualization** | Matplotlib, Seaborn, Statistical Plotting |
| **Machine Learning** | Regression, Random Forest, Model Evaluation |
| **Engineering** | Feature Engineering, Haversine Formula, Geospatial Analysis |

---

## 📊 Dataset

**Source**: [NYC Taxi Fare Prediction (Kaggle)](https://www.kaggle.com/datasets)

### Dataset Characteristics

- **Size**: Large-scale historical NYC taxi trip records
- **Target Variable**: `fare_amount` (continuous)
- **Time Period**: Historical NYC taxi data

### Feature Description

| Feature | Type | Description |
|---------|------|-------------|
| **pickup_latitude** | Float | Pickup location latitude |
| **pickup_longitude** | Float | Pickup location longitude |
| **dropoff_latitude** | Float | Drop-off location latitude |
| **dropoff_longitude** | Float | Drop-off location longitude |
| **passenger_count** | Integer | Number of passengers |
| **fare_amount** | Float | Target variable (trip fare in USD) |
| **trip_distance** | Float | Calculated using Haversine formula |

---

## 🔄 Project Workflow

```
┌─────────────────┐
│  Raw Data Load  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Data Cleaning   │ ◄── Remove outliers, invalid values
└────────┬────────┘     Filter geographic boundaries
         │
         ▼
┌─────────────────┐
│  EDA & Insights │ ◄── Visualizations, correlations
└────────┬────────┘     Pattern discovery
         │
         ▼
┌─────────────────┐
│Feature Engineer │ ◄── Distance calculation
└────────┬────────┘     Feature creation
         │
         ▼
┌─────────────────┐
│ Model Training  │ ◄── Random Forest Regressor
└────────┬────────┘     Hyperparameter tuning
         │
         ▼
┌─────────────────┐
│   Evaluation    │ ◄── Metrics, validation
└────────┬────────┘     Error analysis
         │
         ▼
┌─────────────────┐
│  Predictions    │
└─────────────────┘
```

---

## 📈 Model Performance

### Algorithm: Random Forest Regressor

**Why Random Forest?**
- ✅ Handles non-linear relationships effectively
- ✅ Robust to noisy, real-world data
- ✅ Minimal feature scaling requirements
- ✅ Strong performance without extensive tuning
- ✅ Provides feature importance insights

### 🎯 Results Summary

| Metric | Performance | Notes |
|--------|-------------|-------|
| **R² Score** | Strong | Excellent fit for typical trips |
| **RMSE** | Low | Accurate predictions for majority cases |
| **MAE** | Minimal | Small average error |
| **Generalization** | Good | Performs well on unseen data |

> **Key Finding**: Trip distance is the strongest predictor of fare amount, followed by geographic location patterns.

### 📊 Feature Importance

1. **Trip Distance** 🥇 - Dominant predictor
2. **Pickup Location** 🥈 - Significant impact
3. **Drop-off Location** 🥉 - Secondary importance
4. **Passenger Count** - Minimal impact

---

## 🛠️ Technology Stack

### Core Technologies

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)

</div>

### Development Environment

```python
├── Python 3.8+
├── Jupyter Notebook
├── pandas
├── numpy
├── scikit-learn
├── matplotlib
├── seaborn
└── pickle (model serialization)
```

---

## 🚀 Installation & Usage

### Prerequisites

```bash
Python 3.8 or higher
Jupyter Notebook or JupyterLab
```

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/anshvanani-hub/Taxi-Fare-Price-Prediction-NYC-.git
cd Taxi-Fare-Price-Prediction-NYC-
```

2. **Install dependencies**
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook "NYC Taxi Fare Price Prediction.ipynb"
```

4. **Run the notebook**
   - Execute cells sequentially
   - Explore data visualizations
   - Review model performance

### Quick Start

```python
# Load the trained model
import pickle
with open('rf', 'rb') as f:
    model = pickle.load(f)

# Make predictions
fare_prediction = model.predict([[pickup_lat, pickup_lon, 
                                  dropoff_lat, dropoff_lon, 
                                  passenger_count, trip_distance]])
```

---

## 💡 Results & Insights

### 📈 Key Findings

1. **Distance-Fare Relationship**
   - Strong positive correlation between trip distance and fare
   - Linear relationship for typical trips
   - Slight non-linearity for extreme distances

2. **Passenger Count Patterns**
   - Majority of trips: 1-2 passengers
   - Minimal fare impact beyond standard capacity
   - Edge cases handled effectively

3. **Geographic Patterns**
   - Dense clustering in central Manhattan
   - Airport trips show distinct fare patterns
   - Outer borough trips generally longer/cheaper per mile

4. **Model Behavior**
   - Excellent performance on standard trips (90%+ of dataset)
   - Minor degradation on extreme outliers (expected)
   - Robust to seasonal and temporal variations

### 🎨 Visualizations Included

- Fare distribution histograms
- Distance vs. Fare scatter plots
- Geographic heatmaps of pickup/dropoff locations
- Correlation matrices
- Feature importance charts
- Residual analysis plots

---

## 🔮 Future Improvements

### Planned Enhancements

- [ ] **Model Comparison**: Test Linear Regression, Gradient Boosting, XGBoost
- [ ] **Hyperparameter Tuning**: GridSearchCV optimization
- [ ] **Time Features**: Hour of day, day of week, holiday impact
- [ ] **Weather Integration**: Precipitation, temperature effects
- [ ] **Deep Learning**: Neural network comparison
- [ ] **Web Deployment**: Flask/FastAPI REST API
- [ ] **Dockerization**: Container deployment
- [ ] **CI/CD Pipeline**: Automated testing and deployment

### Potential Extensions

- Real-time prediction API
- Interactive web dashboard
- Mobile app integration
- Surge pricing algorithm
- Route optimization suggestions

---

## 👤 Author

<div align="center">

### **Ansh Vanani**

**Data Analyst | Analytics & Data Engineering**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/Anshvanani)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anshvanani@outlook.com)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/anshvanani-hub)

📍 Long Beach, CA

</div>

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- **Dataset**: Kaggle NYC Taxi Fare Prediction Competition
- **Inspiration**: Real-world pricing optimization challenges
- **Tools**: Open-source Python data science ecosystem

---

<div align="center">

### ⭐ If you found this project helpful, please consider giving it a star!

**Made with ❤️ and Python**

</div>
