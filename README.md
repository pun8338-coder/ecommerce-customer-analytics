# Ecommerce-customer-analytics

## Executive Summary
This project delivers an end-to-end customer analytics pipeline and interactive Power BI dashboard evaluated on e-commerce transaction data (`Online Retail II`)[cite: 7]. By combining **RFM (Recency, Frequency, Monetary) Scoring**, **12-Month Projected CLV**, and **Cohort Analysis**, the project translates raw transaction records into actionable insights for customer retention and marketing ROI optimization[cite: 7, 12, 13, 14].

## Key Performance Indicators (KPIs)
- **Total Revenue:** $8.91M ($8,911,425.90 across 397,885 cleaned rows)[cite: 4, 8, 9]
- **Total Completed Orders:** 18,532[cite: 9]
- **Unique Customers:** 4,338[cite: 4, 9]
- **Core VIP Revenue Contribution:** $6.84M (~76.8% of total revenue driven by 1,268 VIP / Champions customers)[cite: 12]

## Dashboard Visual Previews

### 1. Executive Dashboard Overview (Unfiltered)
![Dashboard Overview](./screenshots/overview.png.png)[cite: 18]

### 2. RFM Segment Distribution View
![RFM Segments](./screenshots/rfm_segments.png.png)[cite: 18]

### 3. Segment Revenue Contribution View
![Segment Revenue](./screenshots/segment_revenue.png.png)[cite: 18]

### 4. Customer-Level Table Preview
![Customer Details](./screenshots/customer_details.png.png)[cite: 18]

### 5. Updated RFM Segment Visual
![Updated RFM Segment Visual](./screenshots/rfmsegment.png)[cite: 18]

### 6. Cohort Retention Visual
![Cohort Retention Visual](./screenshots/Cohort%20retention.png)[cite: 18]

## Customer Segment Distribution

| RFM Segment | Customer Count | Base Percentage | Business Focus & Action |
| :--- | :--- | :--- | :--- |
| **Lost / Hibernating** | 1,290 | 29.76% | Automated low-cost win-back email sequences |
| **VIP / Champions** | 1,268 | 29.23% | Loyalty rewards, early product access, VIP concierge |
| **At-Risk / Need Attention** | 940 | 21.58% | Re-engagement offers before complete churn |
| **Loyal Customers** | 840 | 19.43% | Cross-selling and upselling higher-margin products |

## Repository Structure
```text
ecommerce-customer-analytics/
│
├── C&C Analytics.ipynb                 # Exploratory analysis, KPIs, sales trends & cohort heatmap
├── Final_analysis.ipynb                  # Final pipeline for RFM segments, 12M CLV & CSV exports
│
├── data/
│   ├── online_retail_cleaned.zip         # Cleaned retail data archive
│   ├── rfm_segments.csv                  # RFM scores, segments & 12-month CLV projections
│   ├── cohort_retention.csv              # Monthly cohort retention metrics
│   └── cohort_retention_matrix.csv       # Cohort retention matrix for Power BI heatmap
│
├── dashboard/
│   ├── Power BI dashboard.pbix           # Power BI report file
│   └── dashboard.pbix                    # Renamed Power BI report file
│
├── screenshots/
│   ├── README.md                         # Screenshots directory documentation
│   ├── overview.png.png                  # Full dashboard overview screenshot
│   ├── rfm_segments.png.png              # RFM segments distribution screenshot
│   ├── segment_revenue.png.png           # Segment revenue breakdown screenshot
│   ├── customer_details.png.png          # Customer-level table preview screenshot
│   ├── rfmsegment.png                    # Updated RFM segment visual
│   └── Cohort retention.png              # Cohort retention visual
│
├── Research/
│   └── Written_Report..docx              # Project written report
│
└── README.md                             # Project documentation homepage
