📊 Customer Segmentation Dashboard — RFM Analysis (Power BI)

An interactive Power BI dashboard that segments customers based on their purchasing behavior using the RFM model — Recency, Frequency, and Monetary value. Built on the Superstore dataset to identify high-value customers, at-risk segments, and churn patterns for data-driven marketing decisions.

🎯 Project Overview

Businesses often treat every customer the same way — sending identical offers regardless of their actual value or loyalty. This project solves that problem by scoring every customer on three behavioral dimensions and grouping them into actionable segments such as Champions, Loyal Customers, At Risk, and Lost Customers.

This allows a business to:
    Identify which customers to retain and reward
    Spot customers who are at risk of churning before they leave
    Focus marketing spend on high-value segments instead of treating all customers equally

📌 What is RFM Analysis?

MetricMeaningRecency (R)How recently did the customer make a purchase?Frequency (F)How often does the customer make purchases?Monetary (M)How much money has the customer spent in total?

Each customer is scored on a scale (commonly 1–5) for each metric, and the combined score places them into a segment.

🛠️ Tools & Technologies


Power BI Desktop — Data modeling, DAX calculations, dashboard design
Power Query — Data cleaning and transformation
DAX (Data Analysis Expressions) — RFM scoring logic and calculated measures
Dataset: Adventure Works

⚙️ Steps Followed

Data Import & Cleaning — Imported Superstore dataset into Power BI and cleaned it using Power Query (removed duplicates, handled nulls, formatted date fields)
Data Modeling — Created a customer-level summary table aggregating order history per customer
RFM Scoring — Built DAX measures to calculate:
    Recency score (days since last purchase)
    Frequency score (number of orders)
    Monetary score (total amount spent)
Segmentation Logic — Used DAX to classify customers into segments (Champions, Loyal Customers, At Risk, Hibernating, Lost) based on combined RFM scores
Dashboard Design — Built an interactive report with slicers, segment-wise visuals, and KPI cards
