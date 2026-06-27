# Tableau Executive Sales & Profitability Dashboard

This repository contains the deliverables for **Part 4: Tableau Executive Dashboard & Data Storytelling** of the Business Analytics program. It features an interactive Tableau Executive Dashboard and detailed reports designed to help leadership monitor sales performance, profitability, customer segments, product categories, shipping logistics, and order returns.

---

## Repository Structure

The project matches the required folder structure exactly:
```text
part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx
├── tableau/
│   └── executive_dashboard.twbx
├── outputs/
│   ├── dashboard_story.md
│   ├── business_insights.md
│   └── chart_selection_justification.md
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md
```

---

## 1. Business Problem Summary

Our retail leadership team requires a central executive dashboard to monitor sales, profit margins, and operational performance. Historically, high-level metrics masked issues in specific product categories, regions, or promotional campaigns. 

This dashboard is designed to answer key business questions:
- Which product categories and sub-categories drive growth, and which ones are unprofitable?
- What is the impact of heavy discounting on net profits and return rates?
- At what point do delivery delays impact customer satisfaction ratings?
- Which regions and campaign channels carry the highest return risk?

---

## 2. Dataset Description

The dataset (`data/dashboard_sales_data.xlsx`) contains **4,200 records** representing transactions from 2024 to 2025. It includes 20 columns:
- **Identifiers:** `order_id`, `customer_id`
- **Temporal Fields:** `order_date`, `ship_date`
- **Geographic Fields:** `region`, `state`, `city`
- **Categorical Fields:** `customer_segment` (Consumer, Corporate, Home Office), `category`, `sub_category`, `product_name`, `ship_mode`, `campaign_channel` (Organic, Paid, Email, Social, Referral)
- **Numerical Measures:** `sales`, `quantity`, `discount` (decimal), `profit`
- **Operational Fields:** `return_flag` (1 if returned, 0 otherwise), `delivery_days` (difference between order and ship dates), `customer_rating` (1 to 5 stars)

---

## 3. Calculated Fields Created

To support advanced analysis, the following five custom calculated fields were created in Tableau:

| Calculated Field | Formula / Logic | Business Explanation |
| :--- | :--- | :--- |
| **Profit Margin** | `[profit] / [sales]` | Measures the percentage of sales revenue converted into net profit. |
| **Cost** | `[sales] - [profit]` | Calculates the total cost of goods sold and operational overhead. |
| **Average Order Value (AOV)** | `SUM([sales]) / COUNTD([order_id])` | Determines the average revenue generated per unique transaction. |
| **Return Rate** | `SUM([return_flag]) / COUNT([order_id])` | Calculates the ratio of returned transactions to total transactions. |
| **Shipping Delay Bucket** | `IF [delivery_days] <= 2 THEN "0-2 Days (Early/On Time)" ELSEIF [delivery_days] <= 5 THEN "3-5 Days (Standard)" ELSE "6+ Days (Delayed)" END` | Categorizes delivery times into SLA buckets to identify bottlenecks. |

*Detailed explanations are in [business_insights.md](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/outputs/business_insights.md).*

---

## 4. Dashboard Components & Sheets

The packaged Tableau workbook (`tableau/executive_dashboard.twbx`) contains the following sheets and views:
1. **Sales Trend View:** A combo chart showing monthly sales lines and profit bars over 2024-2025 to monitor growth trends.
2. **Regional Performance View:** A side-by-side bar chart showing sales and profit margins across the East, North, South, and West regions.
3. **Category Profitability View:** A horizontal bar chart of sub-category profits, color-coded to identify low-performing products.
4. **Customer Segment View:** A dual-axis chart comparing segment sales against return rates.
5. **Shipping Performance View:** An analysis of delivery delay impact, correlating delivery times with customer ratings.
6. **Discount vs. Profit View:** A scatter plot with trend lines and a highlighted risk zone showing where discounts become unprofitable.
7. **Return Analysis View:** A heat map crossing regions and acquisition channels to show return risks.
8. **Executive Dashboard:** A consolidated, interactive screen containing KPI cards, key charts, filters, and dashboard actions.

---

## 5. Filters and Interactions Used

- **Global Interactive Filters:**
  - `Region` (East, North, South, West)
  - `Category` (Furniture, Office Supplies, Technology)
  - `Customer Segment` (Consumer, Corporate, Home Office)
  - `Ship Mode` (Same Day, First Class, Second Class, Standard Class)
- **Dashboard Action / Filter Interaction:** Clicking on a region in the regional chart or a category in the category chart automatically filters all other worksheets on the dashboard to isolate that segment.
- **Visual Reference Lines:** Vertical reference lines in the Discount vs. Profit chart mark the **30% discount risk boundary** to guide sales teams.

---

## 6. Key Business Insights Summary

1. **Technology Dominance:** Technology drives **70.9% ($153.90M)** of sales and **84.2% ($28.04M)** of net profit, maintaining a strong **18.22%** profit margin.
2. **Furniture Profit Drain:** Furniture has low profitability (**6.89%** margin) and high return rates (**7.67%**), led by Bookcases (**8.42%** return rate).
3. **Discount Tipping Point:** Discounts above **30%** result in a **negative margin (-4.95%)** and cause return rates to spike to **12.50%**.
4. **Home Office Opportunity & Risk:** The Home Office segment leads in profit margin (**15.51%**) but suffers from the highest return rate (**5.67%**).
5. **Shipping Delay Penalty:** Customer satisfaction ratings drop from **~4.08** to **~3.89** when delivery times exceed 6 days.
6. **Standard Class Efficiency:** Standard Class is our logistics backbone, generating **$122.83M** in sales and the highest margin (**15.54%**).
7. **Social Channel Advantage:** The Social campaign channel achieves a **15.79%** profit margin with the lowest return rate (**3.94%**).
8. **Referral Program Risk:** The Referral channel is highly profitable (**15.73%** margin) but carries a high return rate (**5.61%**).

*Detailed data evidence and actions are in [business_insights.md](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/outputs/business_insights.md).*

---

## 7. Assumptions and Limitations

### Data Assumptions:
- Each row in the dataset represents a unique transaction or line item.
- Shipping durations (`delivery_days`) are calculated as the difference between `order_date` and `ship_date`.
- All monetary values are in USD.

### Dashboard Limitations:
- **Cost Aggregation:** Cost is calculated as `Sales - Profit`, which does not break down manufacturing, shipping, or marketing overhead.
- **Return Context:** The dataset tracks whether an item was returned (`return_flag`), but lacks qualitative reasons (e.g., sizing, transit damage, or late delivery).
- **Customer Lifetime Value (CLV):** The dashboard evaluates order-level metrics rather than tracking long-term customer purchase history.

*Further analysis recommendations are in [dashboard_story.md](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/outputs/dashboard_story.md).*

---

## 8. Dashboard Screenshots

The following screenshots illustrate the design, layout, and analysis views of the dashboard. Click the links below to view the files:

* **Full Executive Dashboard:** [full_dashboard.png](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/screenshots/full_dashboard.png)
* **Sales and Profit Trend View:** [sales_trend_view.png](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/screenshots/sales_trend_view.png)
* **Regional Performance View:** [regional_performance_view.png](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/screenshots/regional_performance_view.png)
* **Category Profitability View:** [category_profitability_view.png](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/screenshots/category_profitability_view.png)
* **Interactive Filter & Action View:** [filter_interaction_view.png](file:///c:/Users/HP/OneDrive/Desktop/Assignment/kajalchowhan_25111088_part4_tableau_dashboard/screenshots/filter_interaction_view.png)
