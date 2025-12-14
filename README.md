# 📈 BigMart Sales Prediction – Regression Analysis

## 📋 Project Overview

BigMart operates a large network of retail stores and wants to understand the properties of products and stores which play a key role in increasing sales. The company has collected sales data for 1559 products across 10 stores in different cities.

## 🚧 Problem Statement:  
Retailers need to forecast future sales to manage inventory, optimize pricing, and plan store expansions. Random guessing leads to stockouts or overstocking, both of which hurt profitability.

## 🧑‍💻 Role: Data Analyst  
Objective: Predict outlet sales using historical data and provide actionable business insights.

## 🎯 Our Goal:
1.  Build a predictive model to estimate the sales of each product at a particular store.
2.  Use historical data including product attributes (weight, visibility, type) and store attributes (size, location, age).
3.  Evaluate the model using R² (variance explained) and RMSE (average error).
4.  Derive Business Strategies to help BigMart increase revenue.

---

## 🛠️ Build & Installation

For detailed instructions on how to install dependencies and run the project, please refer to the Build Guide (BUILD_GUIDE.md).

---

## 🔄 Project Workflow:-

This project follows a structured Data Science lifecycle:

1.  # 📂 Data Loading: 
    - We fetch the BigMart Sales Data directly using the kagglehub library. or upload it from local machine.
    - The dataset contains 8523 observations and 12 features.

2.  # 🧹 Data Cleaning:
    - Missing Values: We impute missing Item_Weight with the Mean and Outlet_Size with the Mode.
    - Inconsistencies: We normalize Item_Fat_Content categories (e.g., converting 'LF', 'low fat' -> 'Low Fat').

3.  # 🔍 Exploratory Data Analysis (EDA):
    - We visualize the Target Variable (Item_Outlet_Sales) and find it is right-skewed.
    - We analyze relationships between features (MRP, Visibility, Outlet Type) and Sales using Scatter Plots and Box Plots.

4.  # ⚙️ Feature Engineering:
    - One-Hot Encoding: We convert categorical variables (like Outlet_Type) into binary columns for the model.
    - Scaling: We use StandardScaler to normalize numerical features. Crucially, we fit the scaler only on the training set to prevent data leakage.

5.  # 🤖 Model Building:
    - We look at Linear Regression as our baseline model.
    - We split the data 80/20 (Train/Test) to ensure fair evaluation.

6.  # 📉 Evaluation:
    - We use R² Score to measure how well the model fits the data.
    - We use RMSE to measure the average error in sales currency.

7.  # 💡 Interpretation & Strategy:
    - We analyze model coefficients to identify key drivers.
    - Finding: Item_MRP and Supermarket Type3 are the biggest positive drivers of sales.
    - Strategy: Focus expansion on high-performance supermarket formats and optimize stock for higher MRP items.
