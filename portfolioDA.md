---
layout: default
title: Portfolio
permalink: /portfolioDA/
---

### [About me (EN)](/) | Portfolio DA (EN) | [Portfolio DS/ML (EN)](/portfolioDS/) | [Articles (EN)](/articles/)

### [Обо мне (RU)](/about_ru/)&nbsp;  | [Портфолио DA (RU)](/portfolioDA_ru/) | [Портфолио DS/ML (RU)](/portfolioDS_ru/) | [Статьи (RU)](/articles_ru/)

---

## Cases:

### [Analysis of 12.8 Million NYC Taxi Trips: ETL Pipeline and Demand Factor Research](https://github.com/mishandri/Data-Analysis/tree/main/%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%BF%D0%BE%D0%B5%D0%B7%D0%B4%D0%BE%D0%BA%20%D1%82%D0%B0%D0%BA%D1%81%D0%B8%20%D0%B2%20%D0%9D%D1%8C%D1%8E-%D0%99%D0%BE%D1%80%D0%BA%D0%B5)
- **Problem:** Identify factors influencing demand, fare, and tipping behavior.
- **Solution:** Built an ETL pipeline in Python: loaded data from cloud storage, performed cleaning, enriched with weather data and taxi zones, and visualized key metrics. Identified peak hours and days, determined areas with the highest tips, and analyzed airport trip patterns.
- **Stack:** Python, Pandas, visualization

---

### [Product and Business Data Visualization in Analytical Dashboards: Marketplace Sales Analysis](https://github.com/mishandri/DA-final-project)
- **Problem:** Lack of an automated pipeline for collecting, storing, and visualizing marketplace sales, customer, and product data.
- **Solution:** Developed an ETL pipeline in Python for daily API data collection and loading into PostgreSQL. Automated execution via cron. Built dashboards in Yandex DataLens with three tabs: overall sales, customers, products. The dashboard was featured in the DataLens Gallery. Ensured a stable data flow for analytics, implemented interactive filters, and conducted a 2023 sales study directly within the dashboard.
- **Stack:** Python, API, PostgreSQL, cron, Yandex DataLens

---

### [Identifying Users with Payment Chains Violating Payment System Policy](https://github.com/mishandri/Data-Analysis/tree/main/%D0%9D%D0%B0%D1%80%D1%83%D1%88%D0%B5%D0%BD%D0%B8%D0%B5%20%D1%83%D1%81%D0%BB%D0%BE%D0%B2%D0%B8%D0%B9%20%D0%BF%D0%BB%D0%B0%D1%82%D1%91%D0%B6%D0%BD%D0%BE%D0%B9%20%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B%20(ClickHouse))
- **Problem:** Needed to detect users whose total successful payments within 24 hours exceed the established limit (20,000,000 units) to prevent fraud and ensure compliance with payment system policies.
- **Solution:** Developed an analytical SQL query for ClickHouse that uses window functions to compute a rolling sum of payments over a 24-hour interval for each transaction and identifies threshold violations. The query enables rapid detection of violations, allows adjustment of the time window and threshold, and supports analysis of suspicious payment chains for further investigation.
- **Stack:** SQL, ClickHouse, window functions

---

### [Unlimited Data Plan Recommendations Based on Traffic Analysis](https://github.com/mishandri/Data-Analysis/tree/main/%D0%A0%D0%B5%D0%BA%D0%BE%D0%BC%D0%B5%D0%BD%D0%B4%D0%B0%D1%86%D0%B8%D0%B8%20%D0%B1%D0%B5%D0%B7%D0%BB%D0%B8%D0%BC%D0%B8%D1%82%D0%BD%D1%8B%D1%85%20%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B9)
- **Problem:** A telecom operator needed to proactively offer unlimited tariff options to subscribers to reduce the risk of data overages and improve customer experience.
- **Solution:** Developed an SQL script for ClickHouse that analyzes subscriber internet traffic consumption over a specified period, identifies the most expensive option, and forecasts monthly usage based on average daily traffic. The script automatically generates a list of subscribers whose forecasted traffic exceeds the limit, along with a recommendation for a specific unlimited option.
- **Stack:** SQL, ClickHouse

---

### [One-Day-Ahead Time Series Forecasting of Successful Payments](https://github.com/mishandri/Data-Analysis/tree/main/%D0%9F%D1%80%D0%BE%D0%B3%D0%BD%D0%BE%D0%B7%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5%20%D0%B2%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE%20%D1%80%D1%8F%D0%B4%D0%B0)
- **Problem:** Required daily forecasting of successful payment volumes for financial planning and anomaly detection.
- **Solution:** Developed an SQL script for ClickHouse that builds a stochastic linear regression model (SGD) on historical data (January–June 2024), using log transformation of the target variable and accounting for weekly seasonality. Forecasting is performed directly within the DBMS. The model provides next-day payment forecasts, evaluates deviations from actual values, and can be integrated into regular analytical workflows.
- **Stack:** SQL, ClickHouse, SGD-regression

---

### [Exploratory and ABC Analysis for a Delivery Service](https://github.com/mishandri/Data-Analysis/tree/main/%D0%98%D1%81%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B9%20%D0%B8%20ABC%20%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B0%20%D0%B4%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D0%BA%D0%B8)
- **Problem:** Required a comprehensive analysis of sales and product assortment for a delivery service to identify key product groups, evaluate promotional effectiveness, and assess profitability.
- **Solution:** Performed data analysis using Pandas: calculated average order value, promotional share, and category-level margins. Conducted ABC analysis by sales volume and revenue for assortment prioritization. Identified the best-selling product group and high-margin subcategories, determined the promotional share in the "Cheeses" category, and created visualizations to support assortment policy decisions.
- **Stack:** Python, Pandas

---

### [Identifying Payment Delinquencies in Credit Products](https://github.com/mishandri/Data-Analysis/tree/main/%D0%92%D1%8B%D1%8F%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5%20%D0%BF%D1%80%D0%BE%D1%81%D1%80%D0%BE%D1%87%D0%B5%D0%BA%20%D0%BF%D0%BB%D0%B0%D1%82%D0%B5%D0%B6%D0%B5%D0%B9%20%D0%BF%D0%BE%20%D0%BA%D1%80%D0%B5%D0%B4%D0%B8%D1%82%D0%BD%D1%8B%D0%BC%20%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82%D0%B0%D0%BC)
- **Problem:** A credit institution needed to monitor delinquency trends to forecast risks, manage the credit portfolio, and respond promptly to deteriorating payment discipline.
- **Solution:** Developed an analytical pipeline in Python to consolidate data from three sources (loan applications, scheduled payments, actual payments). Implemented algorithms for detecting overdue payments by timing and amount, with monthly and weekly aggregation and trend visualization. Identified a steady increase in delinquencies of ~4.4% from June to November 2022 (from 86.57% to 90.94%). Detected peak values in November–December, leading to recommendations for adjusting credit policy, strengthening collection efforts, and increasing provisions.
- **Stack:** Python, 3 data sources

---

### Pharmacy Chain Analytics: ABC/XYZ Analysis, KPI Dashboard, and Reporting Automation
- **Problem:** A pharmacy chain needed automation for processing 1C invoices, assortment analysis, and visualization of key performance indicators for inventory and sales management.
- **Solution:** Developed a data processing pipeline: [processing 1C invoices](https://github.com/mishandri/Data-Analysis/tree/main/%D0%9E%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0%20%D0%BD%D0%B0%D0%BA%D0%BB%D0%B0%D0%B4%D0%BD%D1%8B%D1%85%201%D0%A1) and [automated loading into PostgreSQL](https://github.com/mishandri/Data-Analysis/tree/main/%D0%9F%D0%B0%D0%B9%D0%BF%D0%BB%D0%B0%D0%B9%D0%BD%20%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8%20%D1%87%D0%B5%D0%BA%D0%BE%D0%B2), building a sales data mart. Conducted [ABC/XYZ assortment analysis](https://github.com/mishandri/Data-Analysis/tree/main/%D0%90%D1%81%D1%81%D0%BE%D1%80%D1%82%D0%B8%D0%BC%D0%B5%D0%BD%D1%82%D0%BD%D1%8B%D0%B9%20%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%B0%D0%BF%D1%82%D0%B5%D1%87%D0%BD%D0%BE%D0%B9%20%D1%81%D0%B5%D1%82%D0%B8), [Market Basket Analysis, and created a "product - pharmacy store - sales volume" table](https://github.com/mishandri/Data-Analysis/tree/main/%D0%90%D1%81%D1%81%D0%BE%D1%80%D1%82%D0%B8%D0%BC%D0%B5%D0%BD%D1%82%D0%BD%D1%8B%D0%B9%20%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%B0%D0%BF%D1%82%D0%B5%D1%87%D0%BD%D0%BE%D0%B9%20%D1%81%D0%B5%D1%82%D0%B8). [Visualized network KPIs in a Superset dashboard](https://github.com/mishandri/Data-Analysis/tree/main/%D0%94%D0%B0%D1%88%D0%B1%D0%BE%D1%80%D0%B4%20KPI%20%D0%B0%D0%BF%D1%82%D0%B5%D1%87%D0%BD%D0%BE%D0%B9%20%D1%81%D0%B5%D1%82%D0%B8). Identified non-performing items and categories for assortment optimization, discovered product affinities for cross-selling. The dashboard enabled daily monitoring of key network metrics.
- **Stack:** 1С, PostgreSQL, Superset, ABC/XYZ

---

### [Educational Portal Analytics: Activity Metrics, Retention, and Dashboards](https://github.com/mishandri/Data-Analysis/tree/main/%D0%92%D1%8B%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85%20%D0%B8%D0%B7%20API%20%D1%81%D0%B0%D0%B9%D1%82%D0%B0%20%D0%B2%20PostgreSQL)
- **Problem:** An EdTech platform needed to assess user engagement, identify factors affecting academic performance and retention, and automate monitoring of key metrics for product decisions.
- **Solution:** [Built an ETL pipeline to extract data from the website API into PostgreSQL](https://github.com/mishandri/Data-Analysis/tree/main/%D0%92%D1%8B%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85%20%D0%B8%D0%B7%20API%20%D1%81%D0%B0%D0%B9%D1%82%D0%B0%20%D0%B2%20PostgreSQL), [processed payment and student activity logs](https://github.com/mishandri/Data-Analysis/tree/main/%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D1%81%D1%82%D0%B8%20%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D0%B5%D0%B9). Calculated product metrics (MAU, WAU, DAU, retention), [analyzed activity patterns by time and marketing campaigns, and investigated the correlation between activity and academic performance](https://github.com/mishandri/Data-Analysis/tree/main/%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D1%81%D1%82%D0%B8%20%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D0%B5%D0%B9). [Visualized results in dynamic Metabase dashboards](https://github.com/mishandri/Data-Analysis/tree/main/%D0%94%D0%B8%D0%BD%D0%B0%D0%BC%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B5%20%D0%B4%D0%B0%D1%88%D0%B1%D0%BE%D1%80%D0%B4%D1%8B%20%D0%B2%20Metabase). Identified user activity patterns, determined the correlation between engagement and academic performance, and discovered factors influencing internal balance recharges and deductions. Dashboards enabled the product team to improve user retention in a targeted manner.
- **Stack:** API, PostgreSQL, Metabase, MAU/WAU/DAU

---

### [IT-Resume: Corporate Client Analytics and ETL Pipelines](https://github.com/mishandri/Data-Analysis/tree/main/%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0%20%D0%B4%D0%BB%D1%8F%20%D0%BA%D0%BE%D1%80%D0%BF%D0%BE%D1%80%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D1%85%20%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%BE%D0%B2)
- **Problem:** Needed to provide B2B clients with analytics on their sales and implement automated data processing workflows to improve reporting efficiency.
- **Solution:** Developed ETL pipelines to process corporate client sales data. Configured automated data updates. Ensured data transparency for corporate clients, reduced reporting turnaround time, and improved analytics accuracy through automation.
- **Stack:** SQL, PostgreSQL, CTE, UNION ALL

---
 
### [Retail Chain Analysis: Data Exploration and Power BI Dashboard](https://github.com/mishandri/Data-Analysis/tree/main/%D0%A2%D1%80%D0%B8%20%D1%82%D0%BE%D1%80%D0%B3%D0%BE%D0%B2%D1%8B%D0%B5%20%D1%81%D0%B5%D1%82%D0%B8%20-%20EDA%20%D0%B8%20%D0%B4%D0%B0%D1%88%D0%B1%D0%BE%D1%80%D0%B4)
- **Problem:** A retail chain required an in-depth sales analysis and a user-friendly tool for its analytics team to monitor key performance indicators.
- **Solution:** Conducted exploratory data analysis: evaluated sales dynamics, product categories, and regional characteristics. Built an interactive Power BI dashboard for daily metric monitoring. The dashboard enabled analysts to track KPIs promptly, detect anomalies, and make data-driven decisions.
- **Stack:** Power BI, EDA

---

*Last updated: 2026-11-16*