# Ecommerce Delivery Performance Analysis

## Project Overview

This project analyzes ecommerce order data to understand sales trends, delivery performance, operational efficiency, and customer satisfaction.

The analysis focuses on identifying delivery patterns, operational delays, and the relationship between logistics performance and customer review scores.

---

## Objectives

- Analyze monthly order growth trends
- Evaluate delivery performance
- Identify delivery delays and operational inconsistencies
- Study customer satisfaction patterns
- Explore the relationship between delivery speed and review scores

---

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Dataset

Dataset: Brazilian Ecommerce Public Dataset by Olist

Files used:
- Orders dataset
- Reviews dataset
- Order payments dataset
- Order items dataset

---

## Key Insights

### 1. Strong Order Growth
Order volume increased significantly throughout 2017 and stabilized at high levels during 2018.

### 2. Delivery Performance
Most deliveries were completed within 5–15 days.

### 3. Delivery Delays
While most orders were delivered earlier than estimated, some orders experienced significant delays.

### 4. Customer Satisfaction Relationship
Earlier deliveries were associated with higher customer review scores.

---

## Business Recommendations

- Investigate causes of long-tail delivery delays
- Improve delivery consistency
- Continue early-delivery operational strategies
- Reduce operational inefficiencies causing cancellations and unavailable orders

---

## Visualizations

### Monthly Orders Trend

![Monthly Orders](screenshots/monthly_orders_trend.png)

---
### Order Status Distribution

![Order Status Distribution](screenshots/order_status_distribution.png)

### Delivery Time Distribution

![Delivery Time Distribution](screenshots/delivery_time_distribution.png)

---

### Delivery Delay Distribution

![Delivery Delay Distribution](screenshots/delivery_delay_distribution.png)

---

### Review Score vs Delivery Delay

![Review Score vs Delivery Delay](screenshots/review_scores_vs_delay.png)

---

## Project Structure

```text
ecommerce_profitability_analysis/
│
├── data/
├── notebooks/
├── screenshots/
├── dashboard/
├── README.md
└── reports