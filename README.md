# Customer-churn-analysis
CUSTOMER CHURN ANALYSIS REPORT
1. Project Title

Customer Churn Analysis Using SQL, Python, AI & Power BI

2. Project Overview
Objective

The objective of this project is to analyze customer churn patterns by examining customer demographics, subscription plans, spending behavior, support interactions, and regional trends. AI-based text analysis was also performed on customer exit interview responses to identify the primary reasons behind customer churn. The insights are presented through an interactive Power BI dashboard to support data-driven business decisions.

3. Dataset Description

This project uses two datasets.

Dataset 1 – Customer Churn Data

The dataset contains 93,949 customer records with the following information:

Customer ID
Age
Gender
Region
Subscription Type
Monthly Spend
Support Tickets
Tenure
Signup Date
Churn Flag
Dataset 2 – Exit Interview Data

Contains textual feedback provided by customers explaining why they left the service.

4. Data Cleaning & Preprocessing

The following preprocessing steps were performed using Python (Pandas):

Removed duplicate records.
Corrected Customer IDs (removed unwanted prefixes such as XC).
Removed invalid ages (0 and 123 years).
Standardized categorical values.
Converted Signup Date into DateTime format.
Created Age Group categories.
Removed HTML tags, emojis, NULL values, and unnecessary spaces from Exit Interview text.
Classified Exit Reasons into predefined business categories using AI.
Performed Mood Analysis on customer feedback.
5. Dashboard Overview

The dashboard provides an overview of customer churn through key performance indicators and visualizations.

KPI Cards
Metric	Value
Total Customers	93,949
Churned Customers	19,656
Churn Rate	20.92%
Average Monthly Spend	₹39.44
Average Customer Tenure	60.98 Months
6. Dashboard Insights
Customer Churn Rate

The organization has an overall churn rate of 20.92%, indicating that approximately one out of every five customers has discontinued the service.

Regional Analysis

The churn rate is relatively consistent across all regions, ranging between 20% and 21%. This suggests that customer churn is not concentrated in any single geographic region and may be influenced more by service quality, pricing, or customer experience than location.

Subscription Type Analysis

Customers subscribed to the Standard, Basic, Starter, and Pro plans exhibit the highest churn rates (around 22%), while Enterprise customers have the lowest churn rate (approximately 15%).

This indicates that premium or enterprise customers tend to remain more loyal than customers using lower-tier subscription plans.

Customer Spending Analysis

The average monthly spending comparison shows:

Active Customers: ₹40.36
Churned Customers: ₹35.96

This suggests that customers who remain with the company generally spend more than customers who churn.

Customer Age Analysis

Among all age groups:

Senior customers have the highest churn rate (22.26%).
Mature Adults have the lowest churn rate (20.30%).

Although the variation is relatively small, senior customers may require additional engagement or retention strategies.

Support Ticket Analysis

Customer churn increases as the number of support tickets rises.

The highest churn rate observed exceeds 34%, indicating a strong relationship between frequent support interactions and customer attrition.

This suggests that improving customer support quality and reducing issue resolution time may significantly improve customer retention.

Customer Distribution

Out of 93,949 customers:

79.08% remain active.
20.92% have churned.

Although the majority of customers remain with the company, reducing churn by even a small percentage could lead to substantial revenue improvements.

7. Business Recommendations

Based on the analysis, the following recommendations are proposed:

Improve customer support response time and issue resolution.
Investigate reasons for higher churn among Standard, Basic, Starter, and Pro subscription plans.
Develop customer retention strategies specifically targeting senior customers.
Offer loyalty rewards for long-tenure customers.
Monitor customers with increasing support tickets and proactively engage them before churn occurs.
Review subscription pricing and feature offerings to increase perceived customer value.
8. Tools & Technologies Used
Python (Pandas) – Data Cleaning & Preprocessing
MySQL – Data Analysis using SQL Queries
Power BI – Dashboard Development & Visualization
AI (ChatGPT) – Exit Reason Classification & Mood Analysis
9. Conclusion

This project demonstrates how structured customer data and AI-assisted text analysis can be integrated to understand customer churn. By combining SQL, Python, and Power BI, the project identifies key churn drivers related to subscription plans, customer support, spending behavior, and customer demographics. The insights generated can help organizations implement targeted retention strategies, improve customer satisfaction, and reduce revenue loss due to churn.
