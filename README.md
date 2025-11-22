# E-Commerce Customer Segmentation using RFM Analysis

**Author:** Wahaj  
**Project Type:** Data Science / Machine Learning  

---

## Project Overview

Customer segmentation project using RFM (Recency, Frequency, Monetary) analysis combined with K-Means clustering on UK-based online retail data. Successfully segmented 4,338 customers into 4 actionable marketing groups.

### Key Results
- **4 Customer Segments** identified with distinct behavioral patterns
- **Silhouette Score:** 0.6162 (good cluster separation)
- **Revenue Insights:** Top 5% customers generate 47.7% of revenue
- **Expected Impact:** 15-25% improvement in marketing efficiency

---

## Business Problem

Generic marketing campaigns waste resources by targeting all customers identically. This project segments customers based on purchasing behavior to enable:
- Targeted marketing campaigns
- Personalized customer engagement
- Improved customer retention
- Optimized marketing ROI

---

## Dataset

- **Source:** UK-based online retailer
- **Period:** December 2010 - December 2011
- **Records:** 541,909 transactions → 392,692 after cleaning
- **Customers:** 4,338 unique customers
- **Revenue:** £8,887,208.89 total

---

## Methodology

### 1. Data Preprocessing
- Removed 27.5% invalid records 
- Converted dates to datetime format

### 2. RFM Feature Engineering
- **Recency:** Days since last purchase
- **Frequency:** Number of unique purchases
- **Monetary:** Total spending amount

### 3. Clustering
- Applied StandardScaler normalization
- K-Means algorithm with K=4
- Validated using Elbow Method & Silhouette Score

### 4. Segment Analysis
- Champions: High-value, frequent buyers
- Loyal Customers: Consistent purchasers
- At-Risk: Inactive customers needing re-engagement
- New/Occasional: Infrequent buyers

---

## Results

### Customer Segments

| Segment | Customers | % of Total | Avg Recency | Avg Frequency | Avg Monetary | Revenue % |
|---------|-----------|------------|-------------|---------------|--------------|-----------|
| Champions | 217 | 5.0% | 29 days | 20 orders | £19,550 | 47.7% |
| Loyal | 3,054 | 70.4% | 44 days | 3.7 orders | £1,354 | 46.5% |
| At-Risk | 1,067 | 24.6% | 248 days | 1.6 orders | £479 | 5.7% |

---

## 💡 Marketing Recommendations

### Champions (47.7% revenue)
- VIP loyalty programs
- Early product access
- Exclusive discounts

### Loyal Customers (46.5% revenue)
- Upsell/cross-sell campaigns
- Bundle deals
- Personalized recommendations

### At-Risk (5.7% revenue)
- Win-back email campaigns
- 10-20% discount offers
- Free shipping incentives

---

