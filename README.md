# USA Regional Sales Analysis 📊

## 📌 Project Overview
**Project Name:** USA Regional Sales Analysis
**Data Period:** 2014 - 2018

This repository contains an Exploratory Data Analysis (EDA) of Acme Co.'s sales dataset. The project aims to identify key revenue drivers, uncover seasonal trends, detect outliers, and align performance against budgets to support strategic decision-making.

## 🎯 Objectives
The primary goals of this analysis are to:
* **Identify Drivers:** Pinpoint top-performing products, channels, and regions.
* **Analyze Trends:** Uncover seasonal patterns and anomalies for better inventory planning.
* **Assess Risk:** Spot pricing and margin risks from outlier transactions.
* **Optimize Strategy:** Inform pricing, promotion, and market expansion strategies.

## 🔑 Key Insights

### 1. Seasonality & Trends
* **Yearly Cycles:** Sales consistently cycle between **$24M and $26M**, with clear peaks in late spring (May-June) and troughs in January.
* **Seasonal Pattern:** There is a strong post-New Year surge, a dip in spring (April), and a mid-summer rebound.
* **Anomalies:** A sharp revenue drop in early 2017 was identified as a significant outlier requiring investigation.

### 2. Product Performance
* **Revenue Leaders:** **Product 26 ($118M)** and **Product 25 ($110M)** are the top earners. There is a significant drop-off for mid-tier products ($68M-$75M).
* **Profitability:** **Product 18** and **Product 28** lead in average profit margins (~$8.0K - $8.3K).
* **Pricing:** Profit margins are generally consistent (18-60%) across a wide range of unit prices, indicating uniform pricing strategies.

### 3. Channel & Regional Analysis
* **Channel Dominance:** **Wholesale** drives **54%** of total sales, followed by Distributor (31%) and Export (15%).
* **Channel Profitability:** **Export** is the most profitable channel (37.93% margin), closely followed by Distributor (37.56%), showing well-controlled costs across all channels.
* **Regional Leaders:** The **West region** dominates with **35%** of total sales (~$360M). The Northeast trails significantly (~$210M), signaling a growth opportunity.
* **State Performance:** **California** is the top-performing state with **$230M** in revenue.

### 4. Customer Segmentation
* **Concentration:** The top customer, **Aibox Company**, contributes **$12.5M**. Revenue is highly concentrated, with a steep drop to the 10th customer ($9.9M) and the bottom tier (~$4M).
* **Scalability:** Large customers (>$10M revenue) maintain high margins (36-40%), indicating that scaling up does not erode profitability.
* **Order Values:** The distribution is right-skewed with a mode around **$50K-$60K**, though high-value outliers extend up to $500K.

## 🛠️ Technologies Used
* **Python:** Core programming language.
* **Pandas & NumPy:** Data cleaning, manipulation, and aggregation.
* **Matplotlib & Seaborn:** Static data visualizations (Bar, Line, Box, Scatter plots).
* **Plotly:** Interactive geospatial visualizations (Choropleth map).

## 🚀 Recommendations
Based on the data, the following actions are recommended:
1.  **Diversify Channels:** Reduce reliance on Wholesale by expanding high-margin **Export** initiatives.
2.  **Target the Northeast:** Implement local promotions to close the revenue gap in the Northeast region.
3.  **Manage Outliers:** Investigate low-margin outliers (<18%) to fix cost inefficiencies.
4.  **Customer Retention:** Prioritize retention for top-tier clients (>$10M) as they provide stable, high-margin revenue.

