# 📊 E-Commerce Sales Data Analysis (EDA)

## 📌 Project Description
This project focuses on performing **comprehensive Exploratory Data Analysis (EDA)** on a realistic e-commerce dataset to extract meaningful business insights.  
It covers the complete data analysis pipeline including **data cleaning, preprocessing, visualization, statistical validation, and trend analysis**.

The objective is to understand **sales performance, profitability patterns, customer behavior, and regional trends** using data-driven techniques.

---

## 🎯 Objectives
- Perform data cleaning and preprocessing
- Handle missing values and outliers effectively
- Analyze sales and profit distributions
- Identify relationships between key variables
- Study time-based sales trends
- Apply statistical techniques (CLT & ANOVA)
- Generate actionable business insights

---

## 📂 Dataset Information
- **File Name:** `ecommerce_sales_realistic_final_v3.csv`
- **Type:** Structured CSV dataset

### 📊 Features Include:
- Order Details → OrderID, OrderDate, ShipDate
- Customer Info → CustomerID, CustomerName, Segment
- Location → Country, Region, City
- Product Info → Category, SubCategory, ProductName
- Metrics → Sales, Quantity, Discount, Profit, Revenue

---

## 🛠️ Tech Stack
- **Programming Language:** Python  
- **Libraries:**
  - Pandas → Data manipulation
  - NumPy → Numerical operations
  - Matplotlib → Visualization
  - Seaborn → Statistical visualization
  - SciPy → Hypothesis testing

---

## ⚙️ Data Preprocessing

### ✅ Missing Value Handling
- Numerical columns (`Sales`, `Quantity`, `Discount`, `Profit`) filled using **median**
- Rows with missing categorical values removed

### ✅ Data Type Conversion
- Converted `OrderDate` and `ShipDate` → datetime
- Extracted:
  - `OrderMonth`
  - `OrderYear`

### ✅ Duplicate Removal
- Identified and removed duplicate records

### ✅ Categorical Optimization
- Converted columns to `category` type to improve efficiency

---

## 🚨 Outlier Detection & Treatment

- Used **IQR (Interquartile Range)** method:
  - Q1 (25th percentile)
  - Q3 (75th percentile)
  - IQR = Q3 - Q1

- Applied **capping technique**:
  - Lower Bound = Q1 - 1.5 × IQR
  - Upper Bound = Q3 + 1.5 × IQR

- Visualized using boxplots:
  - Before treatment
  - After treatment

---

## 📈 Exploratory Data Analysis

### 🔹 Univariate Analysis
- Histograms with KDE for numerical features
- Count plots for categorical variables

### 🔹 Bivariate Analysis
- **Sales vs Profit** → Scatter plot
- **Sales by Category** → Box plot
- **Profit by Region** → Bar chart
- **Category vs Region** → Grouped bar chart

### 🔹 Multivariate Analysis
- Correlation heatmap for feature relationships
- Pairplot for multi-variable interactions
- Pivot table heatmap (Region vs Category sales)

---

## 📊 Time Series Analysis

- Created **Year-Month feature**
- Aggregated monthly sales:
  - Grouped by `OrderYear` & `OrderMonth`
- Visualized trend using line chart

### 📌 Insight:
Helps identify **seasonality and sales fluctuations over time**

---

## 📉 Statistical Analysis

### 📌 Central Limit Theorem (CLT)
- Generated 1000 samples (size = 50)
- Computed sample means
- Visualized distribution

✅ Observation:
- Sampling distribution approximates **normal distribution**

---

### 📌 Hypothesis Testing (One-Way ANOVA)

- **Null Hypothesis (H₀):** No difference in mean profit across regions  
- **Alternative Hypothesis (H₁):** At least one region differs  

- Compared:
  - East
  - West
  - North
  - South

- Used:
```python
scipy.stats.f_oneway()
