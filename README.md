# 🏠 Pro-Grade House Price Prediction

A complete **end-to-end machine learning pipeline** for predicting house prices using a dataset of 2.9k+ records.  
Built with **ZenML** for reproducible workflows, **MLflow** for model tracking, and deployed as a REST API with CI/CD-ready architecture.

---

## 📌 Project Overview

This project focuses on building a **modular, production-grade ML pipeline** that handles:
- **Data ingestion** from CSV sources
- **Preprocessing & EDA** (handling missing values, scaling, outlier removal)
- **Feature engineering** for improved model accuracy
- **Model training, evaluation, and deployment**
- **API serving** for real-time predictions

---

## ⚙️ Tech Stack

- **Python** (Pandas, NumPy, Scikit-learn)
- **ZenML** – Pipeline orchestration
- **MLflow** – Model tracking & deployment
- **FastAPI** – REST API for predictions
- **Docker** – Containerized deployment
- **GitHub Actions** – CI/CD integration

---

## 📊 Dataset

- **Size:** 2,930+ records
- **Features:** 30+ features including lot size, location, condition, year built, etc.
- **Target:** House sale price (`SalePrice`)

---

## 🔍 Key Steps

### 1. **Data Ingestion & EDA**
- Read dataset into pipeline
- Performed **univariate & bivariate analysis**
- Identified and handled **10+ columns with missing values** using statistical imputation

### 2. **Feature Engineering**
- Created **20+ derived features** using:
  - Log transforms
  - Standard Scaling & MinMax Scaling
- Removed outliers using **IQR** & **Z-Score** methods

### 3. **Modeling & Evaluation**
- Trained **Linear Regression** model  
- Achieved **R² = 0.92** on test set
- Tracked experiments using **MLflow**

### 4. **Deployment**
- Served model with **FastAPI** as REST endpoint
- Scaled with **3 Gunicorn workers**
