# Mall Customer Segmentation - Marketing Analytics

> Segmenting 200 mall customers into distinct groups using K-Means Clustering to enable targeted marketing strategies.

![Customer Segments](Charts/customer_segments.png)

---

## Project Overview

Understanding customers is the foundation of every successful marketing strategy. Not all customers are the same — some earn high salaries but spend conservatively, while others with modest incomes spend freely. Treating all customers the same way leads to wasted marketing budgets and missed revenue opportunities.

In this project, I analyzed a mall customer dataset containing 200 records across 5 features to answer one core business question:

> "Who are our customers, and how should we market to each group differently?"

Using K-Means Clustering — an unsupervised machine learning technique — I identified 5 distinct customer segments, each with unique behavioral patterns and marketing implications.

Unlike supervised learning (used in my previous projects), K-Means does not require labeled data. It finds natural groupings in the data entirely on its own, making it one of the most powerful and widely used techniques in marketing analytics.

---

## Dataset

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Male or Female |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands |
| Spending Score (1-100) | Mall-assigned score based on spending behavior |

**Dataset shape: 200 rows x 5 columns - Zero missing values**

---

## Key Findings

- **Female customers dominate** mall visits - majority of the customer base
- **Age 30-35** is the most active shopping demographic
- **5 natural customer segments** exist in the data - confirmed both visually and mathematically
- **Premium Customers** (high income, high spending) are the most valuable segment with only 39 customers - highly targeted marketing would yield the best ROI
- **Careful Savers** (high income, low spending) represent the biggest untapped opportunity - they have the money but need the right incentive to spend

---

## Exploratory Data Analysis

### 1. Gender Distribution
![Gender Distribution](Charts/gender_distribution.png)

Female customers make up the majority of mall visitors. This has direct implications for product placement, marketing campaigns, and store layout decisions. Campaigns targeting female preferences would reach the largest share of the customer base.

---

### 2. Age Distribution
![Age Distribution](Charts/age_distribution.png)

The age distribution peaks around 30-35 years, indicating that young to middle-aged adults are the primary mall demographic. Teenagers and senior customers are present but in smaller numbers. Marketing campaigns and product offerings should be optimized for the 28-40 age bracket for maximum reach.

---

### 3. Annual Income vs Spending Score
![Income vs Spending](Charts/income_vs_spending.png)

This scatter plot is the most revealing chart in the project. Even before applying any machine learning, five distinct customer clusters are clearly visible to the naked eye - in the four corners and the center of the chart. This visual confirmation strengthens confidence in the K-Means model output.

---

## Machine Learning Model - K-Means Clustering

### What is K-Means Clustering?

K-Means is an unsupervised machine learning algorithm that groups data points into clusters based on similarity. Unlike classification models, K-Means does not need labeled training data - it discovers natural patterns in the data on its own.

In marketing, this technique is used to identify customer segments without any prior assumptions about who those segments might be.

### Finding the Optimal Number of Clusters - Elbow Method
![Elbow Method](Charts/elbow_method.png)

The Elbow Method plots the inertia (within-cluster variance) against the number of clusters. The optimal number is where the curve bends sharply - like an elbow. In this dataset, the elbow clearly appears at **5 clusters**, confirming what was visible in the scatter plot.

### Customer Segments
![Customer Segments](Charts/customer_segments.png)

The K-Means model with 5 clusters produced the following segments:

| Cluster | Segment Name | Avg Age | Avg Income | Avg Spending | Size |
|---|---|---|---|---|---|
| 0 | Average Customers | 42.7 | $55k | 49 | 81 |
| 1 | Premium Customers | 32.7 | $86k | 82 | 39 |
| 2 | Impulsive Spenders | 25.3 | $25k | 79 | 22 |
| 3 | Careful Savers | 41.1 | $88k | 17 | 35 |
| 4 | Budget Conscious | 45.2 | $26k | 21 | 23 |

### Segment Distribution
![Segment Distribution](Charts/segment_distribution.png)

Average Customers form the largest segment at 81 customers, while Impulsive Spenders and Budget Conscious customers are the smallest groups.

---

## Business Recommendations

Based on the segmentation analysis, here are targeted marketing strategies for each segment:

1. **Premium Customers (Cluster 1)** - The most valuable segment. Offer VIP membership programs, exclusive previews of new collections, and personalized luxury brand promotions. Retaining these 39 customers should be the top priority.

2. **Careful Savers (Cluster 3)** - The biggest untapped opportunity. These customers have high incomes but spend conservatively. Targeted campaigns highlighting value, quality, and exclusivity could unlock significant revenue from this segment.

3. **Impulsive Spenders (Cluster 2)** - Young customers with limited income but high willingness to spend. Flash sales, limited-time offers, and social media campaigns would be highly effective for this group.

4. **Average Customers (Cluster 0)** - The largest segment. Standard loyalty programs, seasonal promotions, and general awareness campaigns would work well here.

5. **Budget Conscious (Cluster 4)** - Low income and low spending. Discount offers and budget-friendly product lines would be the most appropriate strategy.

---

## Technologies Used

- Python 3
- Pandas - data manipulation
- Matplotlib and Seaborn - data visualization
- Scikit-learn - K-Means Clustering
- Jupyter Notebook - development environment

---

## Project Structure

```
Marketing-Customer-Segmentation/
├── Marketing_Analysis.ipynb
├── Mall_Customers.csv
├── README.md
└── Charts/
    ├── gender_distribution.png
    ├── age_distribution.png
    ├── income_vs_spending.png
    ├── elbow_method.png
    ├── customer_segments.png
    └── segment_distribution.png
```

---

*This project was built as part of a data science portfolio to demonstrate skills in unsupervised machine learning, customer segmentation, and marketing analytics.*
