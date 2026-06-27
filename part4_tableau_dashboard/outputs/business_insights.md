# Business Insights & Calculated Fields Report

This report explains the custom calculated fields created in the Tableau workbook and presents eight key business insights derived from the executive dashboard.

---

## Part 1: Calculated Fields in Tableau

To enable advanced financial, operational, and customer analyses, five custom calculated fields were created in Tableau. Their logic and business rationale are detailed below:

### 1. Profit Margin
* **Formula:** `[profit] / [sales]`
* **Data Type:** Number (Decimal) formatted as percentage (`0.0%`).
* **Business Purpose:** Measures the percentage of revenue converted into net profit. It evaluates cost efficiency across regions, segments, categories, and timeframes.
* **Why it matters:** Revenue alone is misleading; high sales with thin margins can expose the business to high operational risks.

### 2. Cost
* **Formula:** `[sales] - [profit]`
* **Data Type:** Number (Decimal) formatted as currency.
* **Business Purpose:** Calculates the total cost of goods sold (COGS) and operational overhead associated with each order line item.
* **Why it matters:** Tracking total cost helps managers analyze cost structures, negotiate supplier contracts, and monitor production and distribution efficiency.

### 3. Average Order Value (AOV)
* **Formula:** `SUM([sales]) / COUNTD([order_id])`
* **Data Type:** Number (Decimal) formatted as currency.
* **Business Purpose:** Determines the average revenue generated per unique transaction.
* **Why it matters:** AOV is a key metric in retail. Increasing AOV is often more cost-effective than acquiring new customers. It helps evaluate pricing strategies and bundle promotions.

### 4. Return Rate
* **Formula:** `SUM([return_flag]) / COUNT([order_id])`
* **Data Type:** Number (Decimal) formatted as percentage (`0.0%`).
* **Business Purpose:** Calculates the ratio of returned transactions to total transactions.
* **Why it matters:** High return rates eat into profit margins, increase reverse logistics costs, and signal potential product quality or description mismatches.

### 5. Shipping Delay Bucket
* **Formula:** 
  ```sql
  IF [delivery_days] <= 2 THEN "0-2 Days (Early/On Time)"
  ELSEIF [delivery_days] <= 5 THEN "3-5 Days (Standard)"
  ELSE "6+ Days (Delayed)"
  END
  ```
* **Data Type:** Text (String) / Categorical.
* **Business Purpose:** Categorizes orders into delivery speed segments to monitor logistics SLAs.
* **Why it matters:** Operational bottlenecks can be identified immediately. It allows analysts to correlate delivery delays with customer satisfaction (ratings) and return rates.

---

## Part 2: Business Insights

Below are eight distinct business insights, supported by data evidence, along with business interpretations and actionable recommendations.

### Insight 1: Technology Category Drives Growth and Profitability (Sales Trend & Profitability)
* **Observation:** The Technology category is the engine of the business, bringing in the vast majority of sales and net profit, with a stable performance over time.
* **Data Evidence:** Technology generated **$153.90M** in sales (70.9% of total revenue) and **$28.04M** in net profit (84.2% of total profit) with a strong profit margin of **18.22%**. In contrast, Furniture generated **$51.64M** in sales but only **$3.56M** in profit (6.89% margin).
* **Business Interpretation:** Technology products (Copiers, Accessories, Phones, and Machines) are high-margin, high-demand items that scale efficiently. The business is heavily reliant on this single category for its financial viability, while the Furniture category operates on thin margins.
* **Recommended Action:** Allocate more marketing budget and inventory capacity to the Technology segment. Implement bundled deals (e.g., phones with accessories) to increase AOV further. Conduct a strategic review of the Furniture cost structure to identify why its margins are so low (6.89%).

### Insight 2: Balanced Regional Sales with South Leading in Volume (Regional Performance)
* **Observation:** Financial performance is relatively balanced across the four primary regions, but the South region stands out as the largest revenue and profit contributor.
* **Data Evidence:** 
  - **South:** $64.69M Sales, $9.99M Profit, **15.44%** Margin
  - **North:** $54.56M Sales, $8.31M Profit, **15.24%** Margin
  - **East:** $48.86M Sales, $7.60M Profit, **15.55%** Margin
  - **West:** $48.91M Sales, $7.40M Profit, **15.14%** Margin
* **Business Interpretation:** The regional distribution is healthy, with profit margins staying consistent between 15.1% and 15.6%. The South region's dominance is driven by high-performing states like Telangana ($14.92M sales, 15.04% margin) and Karnataka ($12.54M sales, 16.60% margin).
* **Recommended Action:** Replicate the sales and distribution playbook used in Telangana and Karnataka to boost revenue in underperforming states such as Odisha ($7.71M sales) and Goa ($8.01M sales).

### Insight 3: High Returns and Low Margins in Furniture Sub-Categories (Category Profitability & Return Patterns)
* **Observation:** All sub-categories under Furniture suffer from low profitability and alarmingly high return rates, with Bookcases and Furnishings being the worst offenders.
* **Data Evidence:** 
  - **Bookcases:** Sales $12.47M, Profit $712K, Margin **5.71%**, Return Rate **8.42%**
  - **Furnishings:** Sales $13.44M, Profit $1.06M, Margin **7.86%**, Return Rate **8.16%**
  - **Chairs:** Sales $12.84M, Profit $1.06M, Margin **8.25%**, Return Rate **7.99%**
  - **Tables:** Sales $12.90M, Profit $732K, Margin **5.67%**, Return Rate **6.16%**
  - *(Compare to Technology sub-categories: Copiers return rate is only 2.72% with an 18.00% margin)*
* **Business Interpretation:** Furniture return rates are double the overall average of 4.55%. High return rates in Furniture are likely caused by transport damage, size mismatches, or quality issues, which eat into the already thin margins.
* **Recommended Action:** Inspect quality controls for Bookcases and Furnishings. Update website product descriptions with detailed dimensions and 3D previews to reduce sizing errors. Assess packaging durability to prevent transit damage.

### Insight 4: Home Office Segment is High Value but High Risk (Customer Segment Behavior)
* **Observation:** The Home Office customer segment generates the highest sales and profit margin, but it represents the highest return risk.
* **Data Evidence:** The Home Office segment generated **$74.50M** in sales and **$11.56M** in profit, leading with a **15.51%** profit margin (vs Consumer at 15.34% and Corporate at 15.18%). However, its return rate is **5.67%**, which is significantly higher than Consumer (3.91%) and Corporate (4.00%).
* **Business Interpretation:** Home Office buyers purchase expensive office setups, leading to a high AOV and margin. However, individual buyers setting up home offices are more selective and return items more frequently if they do not fit their home aesthetics or spatial limits.
* **Recommended Action:** Launch a targeted post-purchase survey specifically for Home Office customers who return items to understand the exact reasons (e.g., comfort, size, color). Offer design consulting services or AR (augmented reality) visualization tools.

### Insight 5: High Discounts (>30%) Eradicate Profits and Spike Returns (Discount Impact & Return Patterns)
* **Observation:** Aggressive discounting (above 30%) fails to drive profitable sales volume and correlates with a massive surge in returned orders.
* **Data Evidence:** 
  - Discounts of **0%** yield a **20.56%** profit margin and a **4.00%** return rate.
  - Discounts of **0% - 10%** yield a **17.01%** profit margin and a **3.17%** return rate.
  - Discounts of **20% - 30%** yield an **8.05%** profit margin and a **5.71%** return rate.
  - Discounts of **30% - 50%** result in a **negative margin of -4.95%** (a net loss of $102,494) and a return rate of **12.50%**.
* **Business Interpretation:** Discounts above 30% destroy profitability. Furthermore, the return rate jumps to 12.5%, indicating that customers buying heavily discounted items may be making impulse purchases or that low-quality stock is being dumped through heavy promotions.
* **Recommended Action:** Enforce a hard ceiling of 30% on all automatic discount promotions. Restructure promotional guidelines so that discounts above 20% require executive approval and are reserved for clearing slow-moving inventory.

### Insight 6: Shipping Delays Directly Hurt Customer Ratings (Shipping Performance)
* **Observation:** Long delivery times have a direct negative impact on customer ratings, which drop significantly when shipping exceeds 6 days.
* **Data Evidence:** Average customer ratings for delivery times of 0 to 5 days remain high and stable (averaging **4.05 to 4.10**). However, for orders taking **7 days**, the average customer rating drops to **3.89**, and for **8 days**, it falls to **3.90**.
* **Business Interpretation:** Customers are sensitive to delivery times. Orders in the "6+ Days (Delayed)" Shipping Delay Bucket lead to poor customer experience, driving down satisfaction scores and potentially reducing customer lifetime value.
* **Recommended Action:** Partner with third-party logistics (3PL) providers to improve transit efficiency, especially for regions with longer delivery times. Highlight shipping delay alerts inside the dashboard to logistics managers.

### Insight 7: Standard Class Shipping Represents the Logistics Backbone (Shipping Performance)
* **Observation:** Standard Class shipping handles the bulk of orders and maintains solid profit margins, making it the financial foundation of logistics.
* **Data Evidence:** Standard Class shipping generated **$122.83M** in sales (56.6% of total revenue) and **$19.09M** in profit, with the highest profit margin of **15.54%** and an average delivery time of **4.71 days**. Same Day shipping, while fast (0.40 days delivery) and low return rate (2.49%), only brought in **$14.56M** in sales.
* **Business Interpretation:** Standard Class shipping is highly optimized, cost-effective, and preferred by customers. Even though standard class takes longer, its margin is superior to First Class (14.52%).
* **Recommended Action:** Continue to promote Standard Class as the default, eco-friendly shipping option. Optimize delivery routes within Standard Class to compress average delivery days closer to 4.0 without increasing operational costs.

### Insight 8: Referral Channel Acquired High-Margin but High-Return Customers (Business Opportunity & Risk)
* **Observation:** The Referral campaign channel has the highest profit margin but also the highest return rate, indicating a mix of high-value acquisition and poor post-purchase alignment.
* **Data Evidence:** Referral channel generated **$21.21M** in sales with a leading profit margin of **15.73%** (compared to Organic at 15.14% and Paid at 15.09%). However, it also suffered from the highest return rate among all channels at **5.61%** (Organic is 4.43% and Social is 3.94%).
* **Business Interpretation:** Referral programs attract motivated customers who buy higher-margin products (e.g. Technology). However, these customers might buy products based on friend recommendations rather than their own needs, leading to a higher rate of buyer's remorse and subsequent returns.
* **Recommended Action:** Adjust the referral incentive structure. Instead of rewarding referrals immediately upon purchase, award referral credits after the 30-day return window closes. Update onboarding emails for referred customers to help them choose the right products.
