# Supply_Chain_Analytics-Demand_Forecasting
End-to-end supply chain analytics project using Python, Machine Learning and Power BI for demand forecasting and inventory optimization
# 📦 Supply Chain Analytics: Demand Forecasting & Inventory Optimization

### An End-to-End Data Analytics & Inventory Planning Project Using Python, Machine Learning and Power BI

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Forecasting-orange)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Supply Chain](https://img.shields.io/badge/Domain-Supply%20Chain-green)

---

## 📌 1. Project Overview

Effective demand forecasting and inventory management are essential for maintaining product availability while controlling inventory costs.

This project focuses on analyzing historical retail sales data, understanding demand patterns, forecasting demand, classifying products based on sales contribution and demand variability, and developing inventory planning recommendations.

Using Python, statistical forecasting techniques, machine learning and Power BI, the project transforms raw retail sales data into meaningful supply chain insights.

**Dataset at a glance:**
- 913,000+ historical sales records
- 10 retail stores
- 50 products
- 1,826 days of historical data
- 500 store-product combinations for inventory analysis

---

## 🎯 2. Project Objectives

- Analyze historical sales and demand trends.
- Understand product-wise and store-wise demand behaviour.
- Apply statistical and machine learning forecasting models.
- Perform ABC and XYZ inventory classification.
- Calculate essential inventory planning parameters.
- Identify products requiring replenishment attention.
- Build an interactive Power BI dashboard for decision support.

---

## 🛠️ 3. Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Time Series Forecasting | ARIMA, SARIMA, Prophet |
| Development Environment | Jupyter Notebook |
| Business Intelligence | Microsoft Power BI |
| Data Handling | CSV, Excel |

---

## 🔍 4. Project Methodology

### Phase 1: Data Cleaning & Exploratory Data Analysis (EDA)

- Inspected the dataset structure and data types.
- Checked missing values and duplicate records.
- Analyzed sales distribution and descriptive statistics.
- Studied daily, monthly and yearly demand patterns.
- Performed store-wise and product-wise sales analysis.
- Calculated average daily demand, standard deviation and demand variability.

**Libraries:** Pandas, NumPy, Matplotlib and Seaborn.

### Phase 2: Demand Forecasting

Implemented and evaluated four forecasting approaches:

1. ARIMA
2. SARIMA
3. Prophet
4. Random Forest

**Model evaluation metrics:**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

The purpose was to compare forecasting approaches and understand their performance on the retail demand data.

### Phase 3: ABC & XYZ Inventory Analysis

**ABC Analysis**

Classified products according to their cumulative contribution to total sales volume.

- A Category: High sales contribution
- B Category: Moderate sales contribution
- C Category: Lower sales contribution

**XYZ Analysis**

Analyzed demand variability using the Coefficient of Variation (CV).

Products were classified into X, Y and Z groups using relative quantile-based segmentation.

**Combined ABC-XYZ Analysis**

Combined both classifications to understand product importance and demand variability for inventory prioritization.

### Phase 4: Inventory Optimization

Calculated important inventory planning parameters:

| Parameter | Purpose |
|---|---|
| Safety Stock | Additional inventory buffer against demand uncertainty |
| EOQ | Economic Order Quantity for order-size planning |
| Reorder Point (ROP) | Inventory level at which replenishment should be considered |
| Inventory Coverage | Estimated number of days current stock can support demand |
| Stockout Risk | Identifying products with low inventory coverage |
| Replenishment Priority | Prioritizing products requiring attention |

Also performed inventory risk categorization based on inventory coverage.

### Phase 5: Power BI Dashboard Development

Developed an interactive dashboard to present the analysis and inventory insights.

**Dashboard Pages**

1. Executive Overview
   - Key inventory performance indicators
   - Historical demand trends
   - Forecasting model comparison

2. Demand Forecasting
   - Demand trends
   - Forecasting analysis
   - Model performance comparison

3. ABC & XYZ Inventory Analysis
   - ABC classification
   - XYZ classification
   - Combined ABC-XYZ matrix
   - Top products by sales volume

4. Inventory Optimization & Replenishment Planning
   - Safety Stock, EOQ and ROP
   - Inventory coverage
   - Inventory risk analysis
   - Replenishment prioritization

---

## 📊 5. Key Project Insights

- Analyzed more than 913,000 historical sales records.
- Examined demand across 10 stores and 50 products.
- Created 500 store-product combinations for inventory analysis.
- Segmented products through ABC and XYZ analysis.
- Calculated safety stock, EOQ and reorder points.
- Identified critical, low-coverage and healthy inventory categories.
- Developed an interactive dashboard to communicate findings.

---

## 💡 6. Business Applications

The analysis can support retail supply chain operations through:

- Better understanding of product demand.
- Data-driven inventory planning.
- Identification of high-priority products.
- Improved replenishment planning.
- Monitoring of potential stockout risks.
- Better visibility into store and product performance.

---

## ⚠️ 7. Assumptions & Limitations

- The current stock values are simulated for analytical purposes and do not represent actual store inventory.
- Lead time, service level, ordering cost and holding cost are illustrative assumptions.
- XYZ classification uses relative quantile-based segmentation of demand variability.
- Forecasting performance depends on the evaluation method and forecast horizon.
- The dataset does not contain actual procurement, supplier or warehouse operational data.

These limitations are disclosed to distinguish analytical assumptions from actual operational information.

---

## 📁 8. Repository Structure

```text
Supply-Chain-Analytics-Inventory-Optimization/
│
├── README.md
│
├── Dataset/
│   └── Retail_Sales_Data.csv
│
├── Notebooks/
│   └── Supply_Chain_Analytics.ipynb
│
├── Output/
│   ├── Inventory_Optimization_Final.csv
│   ├── Inventory_Risk_Summary.csv
│   ├── Replenishment_Priority.csv
│   └── ABC_Analysis.csv
│
├── PowerBI/
│   ├── Inventory_Optimization_Dashboard.pbix
│   └── Dashboard_Screenshots/
│
└── Documentation/
    └── Project_Documentation.md
```

---

## 🚀 9. Future Scope

- Integrate real-time inventory data.
- Explore automated demand forecasting.
- Incorporate supplier lead-time variability.
- Extend inventory optimization across multiple warehouses.
- Develop an automated inventory monitoring system.

---

## 👩‍💻 10. Author

**B.Tech – Production & Industrial Engineering**  
National Institute of Technology, Jamshedpur

**Areas of Interest:** Supply Chain Management | Operations | Inventory Optimization | Data Analytics | Demand Planning

---

### ⭐ If you find this project useful, feel free to explore the repository!
