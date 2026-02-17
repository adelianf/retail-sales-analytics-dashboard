# 📊 Sales & Operational Analytics Dashboard (Retail PoS Case Study)

## 🧠 Business Objective
This project analyzes retail Point-of-Sale (PoS) transaction data to generate actionable insights and build a sales and operational dashboard that supports data-driven decision-making in retail business environments.

---

## 📦 Dataset
The dataset contains transactional retail sales data from a supermarket, including:

- Transaction ID
- Date and Time of purchase
- Product category
- Unit price and quantity
- Branch and city
- Customer type (Member vs Normal)
- Payment method
- Revenue and profit metrics

---

## 📊 Key Performance Indicators (KPI)

The following KPIs are calculated to evaluate business performance:

- **Total Revenue**
- **Total Transactions**
- **Average Transaction Value (ATV)**
- **Total Profit**
- **Profit Margin**

---

## 📈 Analysis Approach

The analysis process includes:

1. **Data Cleaning & Preparation**
   - Handling data types and formatting
   - Converting date and time into datetime
   - Creating additional time-based features (hour, weekday, month)

2. **Exploratory Data Analysis**
   - Sales trend over time
   - Revenue distribution
   - Category and branch performance

3. **Behavioral Analysis**
   - Peak hour identification
   - Customer type analysis
   - Payment method preference

---

## 📊 Dashboard Preview

### 📈 Daily Sales Trend
![Daily Sales](figures/daily_sales.png)

### ⏰ Sales by Hour
![Sales by Hour](figures/sales_by_hour.png)

### 📦 Revenue by Category
![Category](figures/category_sales.png)

### 🏪 Revenue by Branch
![Branch](figures/branch_sales.png)

### 💳 Payment Method
![Payment](figures/payment_method.png)

---

## 🔍 Key Insights

1. Sales show a fluctuating pattern with noticeable spikes at the beginning and end of the month, indicating the influence of payday cycles on customer spending behavior.

2. Peak sales occur around **19:00**, reflecting after-work shopping activity, while the lowest sales occur around **17:00**, likely during commuting hours.

3. The highest revenue contribution comes from **Food & Beverages**, while **Health & Beauty** contributes the least. However, overall category contributions are relatively balanced, indicating a diversified product portfolio.

4. **Branch Giza** shows the highest sales performance, while other branches demonstrate relatively stable and similar revenue levels.

5. **Member customers** contribute significantly more revenue than non-members, highlighting the effectiveness of loyalty programs.

6. **Cash and E-wallet** are the most dominant payment methods with relatively similar contributions, while credit card usage is the lowest.

---

## 💡 Business Recommendations

Based on the analysis, the following strategies are recommended:

### 1. Inventory Optimization
Increase stock availability for high-demand categories such as Food & Beverages, especially during peak periods (early and end of the month and evening hours).

### 2. Time-based Promotion Strategy
Introduce promotions during low-traffic hours (e.g., 16:00–18:00) to boost sales and maximize store utilization.

### 3. Customer Loyalty Strategy
Enhance membership programs by offering rewards, cashback, or exclusive promotions to encourage repeat purchases and increase customer retention.

### 4. Digital Payment Promotion
Encourage the use of e-wallet and cashless payments through promotional campaigns and partnerships with payment providers.

### 5. Branch Performance Optimization
Analyze the success factors of the top-performing branch (Giza) and replicate best practices across other branches.

### 6. Peak-period Sales Campaign
Launch targeted campaigns during high-spending periods (beginning and end of the month) to maximize revenue opportunities.

---

## ⚠️ Limitations & Future Work

- The dataset covers a limited time period
- No detailed inventory or supply chain data is included
- Future improvements may include:
  - demand forecasting
  - customer segmentation
  - basket analysis

---

## 🚀 Project Value

This project demonstrates how raw retail PoS data can be transformed into meaningful business insights and visual dashboards to support revenue growth, operational efficiency, and better decision-making.