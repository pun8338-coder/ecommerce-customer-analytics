# E-Commerce Customer Analytics

RFM segmentation, 12-month customer lifetime value (CLV) and cohort retention analysis on the **Online Retail II** dataset, built with Python and Power BI.

## Executive Summary
This project turns raw e-commerce transactions into customer segments, CLV estimates and retention insights that marketing can act on. Python handles cleaning and calculations, then exports CSV files that feed an interactive Power BI dashboard.

## Key Performance Indicators
| Metric | Value |
| :--- | :--- |
| Total revenue | $8,911,425.90 (397,885 cleaned rows) |
| Completed orders | 18,532 |
| Unique customers | 4,338 |
| Champions | 1,139 customers (26.26%) generating $5.93M (66.5% of revenue) |
| Average 12-month CLV | $5,379 (median $2,923) |
| Period covered | 1 Dec 2010 to 9 Dec 2011 |

## Methodology

### 1. Data cleaning (`C&C Analytics.ipynb`)
Raw data: 541,910 rows. Cleaned data: 397,885 rows (about 73% kept).
- Dropped rows with no Customer ID.
- Removed cancellations and invalid records: `Quantity <= 0` or `Price <= 0`.
- Converted `InvoiceDate` to datetime and `Customer ID` to integer.
- Added `TotalSales = Quantity x Price`.

### 2. RFM scoring (`Final_analysis.ipynb`)
- **Recency:** days from the customer's last purchase to a snapshot date (last invoice date + 1 day).
- **Frequency:** number of unique invoices.
- **Monetary:** total spend.
- Each metric is scored 1 to 5 with quintiles (`pd.qcut`). Frequency and monetary are ranked first to break ties. Recency is reversed so that 5 means most recent.

### 3. Segmentation rules
Segments are assigned from the R and F scores, checked in this order:

| Segment | Rule |
| :--- | :--- |
| Champions | R >= 4 and F >= 4 |
| Loyal Customers | R >= 3 and F >= 3 |
| New / Promising | R >= 4 and F <= 2 |
| At Risk | R <= 2 and F >= 3 |
| Needs Attention | R = 3 and F <= 2 |
| Hibernating | All other customers |

### 4. 12-month projected CLV
```
CLV = Average order value x Monthly purchase frequency x 12
```
- Average order value = total spend / number of orders.
- Monthly frequency = orders / months between first and last purchase (minimum 1 month).
- This is a run-rate estimate. It assumes customers keep buying at their past pace and has no churn probability.

### 5. Cohort retention
Customers are grouped by the month of their first purchase. The retention matrix shows the share of each cohort that purchases again in each following month (months 0 to 12).

## Customer Segment Distribution

| RFM Segment | Customers | Share | Revenue | Avg 12M CLV | Business Focus & Action |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **Champions** | 1,139 | 26.26% | $5.93M | $7,017 | Loyalty rewards, early access, VIP concierge |
| **Loyal Customers** | 821 | 18.93% | $1.36M | $4,399 | Cross-sell and upsell higher-margin products |
| **At Risk** | 643 | 14.82% | $0.80M | $4,881 | Re-engagement offers before churn |
| **Needs Attention** | 351 | 8.09% | $0.16M | $4,560 | Promotional offers and discounts |
| **New / Promising** | 319 | 7.35% | $0.15M | $4,252 | Welcome and second-purchase offers |
| **Hibernating** | 1,065 | 24.55% | $0.52M | $5,291 | Automated low-cost win-back emails |

Source: `data/rfm_segments.csv`. Total: 4,338 customers, $8.91M.

## Cohort Retention Highlights
- Month 0 is always 100%, because every customer buys in their first month.
- Most 2011 cohorts keep about 15% to 24% of customers in month 1.
- The December 2010 cohort retains best, with 36.6% in month 1 and 50.3% in month 11.
- Recent cohorts have fewer months of history, so their later columns are empty or partial.

## Dashboard Previews

### Current dashboard (Power BI)
**CLV / Segments page**

![CLV and Segments page](./screenshots/rfmsegment.png)

**Cohort Retention page**

![Cohort Retention page](./screenshots/Cohort%20retention.png)

### Earlier dashboard version
These screenshots come from an earlier version that grouped customers into four tiers. The current dashboard uses the six segments above.

![Dashboard Overview](./screenshots/overview.png.png)
![RFM Segments](./screenshots/rfm_segments.png.png)
![Segment Revenue](./screenshots/segment_revenue.png.png)
![Customer Details](./screenshots/customer_details.png.png)

## Limitations
- Outliers are not treated. Only invalid records (missing ID, non-positive quantity or price) are removed. One customer with a single $77K order projects to a $926K CLV, which lifts the average.
- Non-product rows such as POSTAGE and Manual still appear in top-products results.
- CLV is a simple run-rate, not a probabilistic model.
- The monetary score is calculated but not used in the segment rules.
- No campaign results are measured, so the recommended actions are hypotheses to test.

## Future Work
- Filter non-product rows and test an outlier rule (for example, IQR or percentile capping).
- Add a churn probability model (BG/NBD with Gamma-Gamma) for CLV.
- Run A/B tests of each segment's recommended action.

## Repository Structure
```text
ecommerce-customer-analytics/
├── C&C Analytics.ipynb        # Data cleaning, KPIs, sales trends & cohort heatmap
├── Final_analysis.ipynb       # RFM segments, 12M CLV, cohort matrix & CSV exports
├── data/
│   ├── online_retail_cleaned.zip     # Cleaned retail data archive
│   ├── rfm_segments.csv              # RFM scores, segments & 12-month CLV
│   ├── cohort_retention.csv          # Monthly cohort retention (long format)
│   └── cohort_retention_matrix.csv   # Retention matrix for the Power BI heatmap
├── dashboard/
│   ├── Power BI dashboard.pbix       # Power BI report file
│   └── dashboard.pbix                # Renamed Power BI report file
├── screenshots/                      # Dashboard screenshots
├── Research/
├── Written_Report.docx               # Project written report
└── README.md
```
