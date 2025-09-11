# Regional_Sales_Performance
Regional Sales Performance Analysis examines and visualizes sales data across regions to uncover trends, strengths, and gaps. It involves data cleaning, EDA, KPI analysis, and visualizations like heatmaps and time-series plots. Insights guide strategic decisions, with optional predictive analytics for future planning.

Table of Contents

Overview

Features

Dataset

Installation

Usage

Model

Results

Contributing

License

Overview

This project analyzes the Superstore dataset (2014–2017) to identify trends, understand profit drivers, evaluate customer segments, and build predictive models for future profits. The analysis covers sales patterns, top-performing products, regions, sub-categories, customer segmentation (RFM), and shipping performance. Key insights inform business decisions, marketing strategies, and inventory planning.

Features

Explores sales, profit, discount, and shipping trends.

Identifies top and loss-making sub-categories.

Performs RFM customer segmentation.

Visualizes trends using heatmaps, bar plots, scatter plots, and word clouds.

Predicts profits using Random Forest and XGBoost regressors.

Applies time series analysis and exponential smoothing for forecasting.

Provides actionable business recommendations.

Dataset

Source: Sample - Superstore.csv

Entries: 9,994

Columns: 21, including Order ID, Order Date, Sales, Profit, Discount, Category, Sub-Category, Region, and more.

Format: CSV

Usage: Place the dataset in /content/Sample - Superstore.csv or update path in the notebook.

Installation
Prerequisites

Python 3.x

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Statsmodels

XGBoost

WordCloud

SHAP

Install dependencies using:

pip install -r requirements.txt

Usage

Clone the repository:

git clone https://github.com/your-username/superstore-sales-analysis.git
cd superstore-sales-analysis


Run the Jupyter Notebook:

jupyter notebook Superstore_Analysis.ipynb


Expected outputs:

Data exploration tables (df.head(), df.info())

Visualizations for sales, profit, and discounts

Customer segmentation charts (RFM)

Predictive modeling results with feature importances and SHAP plots

Forecasted sales using exponential smoothing

Model

Random Forest Regressor: Best hyperparameters – n_estimators=100, max_depth=None, min_samples_split=2, min_samples_leaf=1.

Cross-validated R²: 0.5245

Test RMSE: 238.70

Key features: Discounted Sales, Sales, Discount, Sales per Quantity

XGBoost Regressor:

Test RMSE: 256.57

Test R²: -0.3576

Feature engineering included creating Discounted Sales, Profit Margin, Shipping Time, Sales per Quantity, and time features (OrderY, OrderM, YearMonth).

Categorical encoding applied for Segment, Region, Category, and Ship Mode.

Results

Total Sales: $2,297,200.86

Total Profit: $286,397.02

Average Order Value: $458.61

Unique Customers: 793

Top Sales Months: [Period('2017-11', 'M'), Period('2016-12', 'M'), Period('2017-09', 'M'), Period('2017-12', 'M'), Period('2014-09', 'M')]

Highest Sales Region: West

Top Sales Category: Technology

Most Loss-Making Sub-Categories: Tables, Bookcases, Supplies, Fasteners, Machines, Labels, Art, Envelopes, Furnishings, Appliances

Average Shipping Time: 3.96 days

Visualizations include monthly trends, heatmaps, bar charts, scatterplots, word clouds, and RFM clusters.
