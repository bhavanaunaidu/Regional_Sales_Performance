# Regional_Sales_Performance
Regional Sales Performance Analysis examines and visualizes sales data across regions to uncover trends, strengths, and gaps. It involves data cleaning, EDA, KPI analysis, and visualizations like heatmaps and time-series plots. Insights guide strategic decisions, with optional predictive analytics for future planning.

Table of Contents

*[Overview](#Overview)
*[Features](#Features)
*[Dataset](#Dataset)
*[Installation](#Installation)
*[Usage](#Usage)
*[Exploratory Data Analysis (EDA)](#Exploratory Data Analysis (EDA))
*[Feature Engineering](#Feature Engineering)
*[Predictive Modeling](#Predictive Modeling)
*[Insights & Recommendations](#Insights & Recommendations)
*[Contributing](#Contributing)
*[License](#License)

------

## Overview

This project analyzes 9,994 transactions from a Superstore dataset to identify sales trends, top-performing products, profit drivers, and customer segments. The goal is to deliver actionable business insights and build predictive models to forecast profit for upcoming orders. Techniques used include data cleaning, exploratory data analysis, feature engineering, RFM segmentation, time series analysis, and machine learning (Random Forest & XGBoost).

------

## Features

*Analyze sales, profit, and discount patterns.
*Identify top-performing regions, states, cities, and products.
*RFM customer segmentation for targeted marketing.
*Monthly and seasonal trend analysis.
*Loss-making sub-category identification.
*Predictive modeling using Random Forest and XGBoost.
*Feature importance and SHAP explainability.
*Forecasting future sales using Exponential Smoothing.

## Dataset

CSV file: Sample - Superstore.csv

9,994 rows × 21 columns

Key columns: Order ID, Order Date, Ship Date, Sales, Quantity, Discount, Profit, Region, Category, Sub-Category

Dataset contains US sales transactions between 2014–2017.

## Installation

Prerequisites
*Python 3.x
*Pandas
*NumPy
*Matplotlib
*Seaborn
*Scikit-learn
*Statsmodels
*XGBoost
*SHAP
*WordCloud

Install dependencies:

pip install -r requirements.txt

## Usage

Clone the repository:

git clone https://github.com/your-username/superstore-analysis.git
cd superstore-analysis


Run the Jupyter Notebook:

jupyter notebook Superstore_Analysis.ipynb


Outputs include:

Sales & profit trends

Customer segmentation visualizations

Top regions, states, cities, and products

Feature importance & model predictions

Forecasting plots

## Exploratory Data Analysis (EDA)

Correlation matrix of numeric features.

Boxplots for Sales, Profit, and Discount.

Monthly and yearly sales trends (line plot & heatmap).

Region-wise, state-wise, and city-wise sales/profit analysis.

Category & sub-category analysis with pie charts & bar plots.

Wordcloud for top products.

Impact of discount on profit.

Loss-making sub-categories identification.

## Feature Engineering

Extracted YearMonth, OrderY, OrderM.

Calculated Discounted Sales, Sales per Quantity, Profit Margin, Shipping Time.

RFM features for customer segmentation.

Categorical encoding using one-hot encoding.

## Predictive Modeling

# Random Forest Regressor

Split data: 80% train, 20% test

Best R2 Score (CV): 0.73

Test RMSE: 238.70

Top features: Discounted Sales, Sales, Discount, Sales per Quantity

# XGBoost Regressor

Test RMSE: 256.57

Test R2 Score: -0.36

Model Explainability

SHAP summary plot for feature impact.

Cross-validated R2 mean: 0.52

# Insights & Recommendations

Sales peak in December, low during spring & late summer — plan promotions accordingly.

West region & California drive the most sales and profit.

Technology category has the highest profit margin; Furniture underperforms.

Loss-making sub-categories: Tables, Bookcases, Supplies, etc.

RFM segmentation shows a large number of recent customers — loyalty programs recommended.

Top predictive features: Sales, Quantity, Discounted Sales, Region, Category, Segment.

3-month moving average smooths sales volatility for planning.

Key Business Metrics:

Total Sales: 2,297,200.86

Total Profit: 286,397.02

Average Order Value: 458.61

Total Orders: 793

Unique Customers: 793
