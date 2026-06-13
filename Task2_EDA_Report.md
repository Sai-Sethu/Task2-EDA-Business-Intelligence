
# Task 2: Exploratory Data Analysis (EDA) & Business Intelligence

## Introduction

Exploratory Data Analysis (EDA) is a critical step in the data analytics process that helps uncover patterns, trends, relationships, and anomalies within a dataset. The objective of this task was to analyze customer data, perform statistical analysis, create visualizations, and derive meaningful business insights that can support data-driven decision-making.

This project demonstrates the complete EDA workflow, including data understanding, descriptive statistics, visualization, correlation analysis, and dashboard development.

---

# Dataset Overview

The dataset contains customer demographic and financial information.

### Dataset Attributes

- Customer_ID
- Name
- Gender
- Age
- City
- Annual_Income
- Spending_Score
- Age_Group

### Dataset Dimensions

- Total Records: 7
- Total Features: 8

The dataset provides information that can be used to understand customer demographics, spending behavior, and income patterns.

---

# Data Exploration and Profiling

Initial exploration was performed to understand the structure of the dataset.

Activities performed:

- Dataset shape analysis
- Data type inspection
- Descriptive statistics generation
- Category distribution analysis
- Correlation analysis

This process provided a better understanding of the available information before performing visualization and business analysis.

---

# Descriptive Statistics

## Key Metrics

- Total Customers: 7
- Average Annual Income: ₹63,143
- Highest Spending Score: 90
- Male Customers: 4
- Female Customers: 3
- Cities Covered: 4

The descriptive statistics provide a summary of customer demographics and financial characteristics.

---

# Exploratory Data Analysis

## 1. Annual Income Distribution

A histogram was created to visualize annual income distribution.

### Observation

- Most customers fall within the middle-income category.
- Income values are concentrated between ₹50,000 and ₹70,000.

### Business Insight

Understanding income distribution helps businesses identify target customer segments and design suitable pricing strategies.

---

## 2. Age Group Distribution

A bar chart was used to analyze customer age groups.

### Observation

- Adult customers form the largest customer segment.
- Young customers represent the second-largest segment.
- Middle-aged customers represent a smaller proportion.

### Business Insight

Marketing campaigns can be tailored toward adult customers as they represent the majority segment.

---

## 3. Gender Distribution

A pie chart was used to analyze customer gender representation.

### Observation

- Male Customers: 57.1%
- Female Customers: 42.9%

### Business Insight

The dataset contains a relatively balanced gender distribution, allowing businesses to design inclusive marketing strategies.

---

## 4. Customer Distribution by City

A bar chart was created to analyze city-wise customer distribution.

### Observation

- New York, Chicago, and Houston have the highest customer representation.
- Los Angeles contains fewer customers.

### Business Insight

Businesses can investigate opportunities to expand customer acquisition in cities with lower representation.

---

# Business Questions and Answers

## Question 1
Which age group has the highest number of customers?

Answer:
Adult customers form the largest customer segment.

---

## Question 2
What is the average annual income of customers?

Answer:
The average annual income is approximately ₹63,143.

---

## Question 3
Which city has the highest customer count?

Answer:
New York, Chicago, and Houston have the highest customer representation.

---

## Question 4
What is the highest spending score?

Answer:
The highest spending score recorded in the dataset is 90.

---

## Question 5
Which gender group has more customers?

Answer:
Male customers slightly outnumber female customers.

---

# Correlation Analysis

A correlation matrix and heatmap were generated to identify relationships among numerical variables.

## Correlation Results

- Age and Annual Income: 0.82
- Age and Spending Score: -0.75
- Annual Income and Spending Score: -0.45

### Interpretation

- Age and Annual Income show a strong positive correlation.
- Age and Spending Score show a strong negative correlation.
- Annual Income and Spending Score show a moderate negative correlation.

### Business Insight

Correlation analysis provides useful information for customer segmentation and customer behavior analysis.

---

# Dashboard Development

A Customer Analytics Dashboard was created to consolidate important metrics and visualizations.

Dashboard Components:

- KPI Cards
- Annual Income Histogram
- Age Group Distribution Chart
- Gender Distribution Pie Chart
- City Distribution Chart
- Correlation Heatmap

The dashboard provides a single view of customer demographics, income distribution, and spending behavior.

---

# Key Findings

1. Adult customers form the largest customer segment.
2. Average annual income is approximately ₹63,143.
3. Male customers slightly outnumber female customers.
4. Age and Annual Income show a strong positive correlation.
5. Age and Spending Score show a strong negative correlation.
6. Customer distribution is spread across four cities.
7. Spending behavior varies significantly among customers.

---

# Conclusion

This Exploratory Data Analysis project successfully transformed raw customer data into meaningful business insights through statistical analysis, visualization, and dashboard development.

The analysis revealed relationships between customer demographics, income levels, and spending behavior. The findings can support customer segmentation, targeted marketing strategies, and future business intelligence initiatives.

Overall, this project strengthened practical skills in Python, Pandas, Matplotlib, Seaborn, data visualization, business intelligence, and dashboard creation.
