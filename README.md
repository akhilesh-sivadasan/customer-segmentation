# Customer Segmentation Analysis

RFM-based customer segmentation using K-Means clustering on 96K+ e-commerce customers.

## Methodology

1. Built RFM features (Recency, Frequency, Monetary)
2. Found Frequency=1 for all (no repeat customers in dataset)
3. Segmented on Recency + Monetary using K-Means
4. Identified 4 distinct customer segments

## Segments

| Segment | Customers | % | Avg Recency | Avg Spend |
|---------|-----------|---|-------------|-----------|
| Recent | 33,727 | 35% | 90 days | $97 |
| Low Value | 33,603 | 35% | 258 days | $91 |
| Churned | 21,473 | 23% | 461 days | $97 |
| High Value | 6,698 | 7% | 239 days | $492 |

## Key Finding

7% of customers (High Value) spend 5x more than average. These should be prioritized for retention while Recent customers are nurtured to increase spend.

## Visualizations

![Customer Segments](outputs/segments.png)

![Elbow Method](outputs/elbow_plot.png)

## Business Recommendations

- **High Value:** VIP programs, dedicated support
- **Recent:** Upsell campaigns, product recommendations  
- **Low Value:** Win-back campaigns, discounts
- **Churned:** Deep discounts or let go

## Tech Stack

- Python (pandas, scikit-learn)
- K-Means clustering
- DuckDB for data extraction

## Data Source

[Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)