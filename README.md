# 📱 Indian Tablet Analysis Using Web Scraping

## 📌 Project Overview
This project focuses on collecting and analysing Indian tablet product data using web scraping and Exploratory Data Analysis (EDA).

The main objective is to understand tablet prices, brands, RAM, storage, battery capacity, display size, and customer ratings.

## 🎯 Objectives
- Collect tablet data using web scraping.
- Analyse tablet prices across different brands.
- Compare RAM, storage, and battery capacity.
- Identify popular tablet brands.
- Find useful insights through data visualization.
- Understand factors influencing tablet prices.

## 🛠️ Technologies Used
- Python
- Selenium
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Regular Expressions (Regex)
- Jupyter Notebook

## 📂 Data Collection
- **Data Source:** Smartprix
- **Method:** Automated Web Scraping
- **Records Analysed:** 1,000 tablet products.

## 📊 Dataset Description

The dataset contains the following columns:

- Brand
- Model
- Price
- RAM
- Internal Storage
- Battery Capacity
- Display Size
- Processor
- Operating System
- Rating

## 🧹 Data Cleaning
- Checked missing values.
- Handled missing values using Mode and Median imputation.
- Converted columns into appropriate data types.
- Replaced missing operating system and processor values with Unknown.
- Prepared numerical and categorical columns for analysis.

## 📈 Exploratory Data Analysis

Different visualizations were used:

1. Histogram – Tablet Price Distribution.
2. Pie Chart – Brand Distribution.
3. Bar Chart – Brand vs Operating System.
4. Scatter Plot – RAM vs Price.
5. Box Plot – RAM vs Price.
6. Heatmap – Correlation Between Tablet Features.

## 🧪 Hypothesis Testing
Performed statistical analysis using:

- One-Way ANOVA
- Two-Way ANOVA

Analysed the relationships between:
- RAM and Price.
- Battery Capacity and Price.
- Rating and Price.

## 🔍 Key Insights
- Xiaomi has the highest number of tablet products.
- Most tablets have 8 GB RAM.
- 128 GB and 256 GB are common storage options.
- Most tablets have 11–12 inch displays.
- Most tablets have around 10,000 mAh battery capacity.
- Tablet prices vary from budget-friendly to premium.

## 💡 Conclusion
Successfully collected and analysed 1,000 tablet products using web scraping and EDA.

This project helped identify tablet market trends and understand how different specifications relate to tablet prices.
