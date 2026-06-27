# Chart Selection Justification Report

This report documents the design choices and chart selections applied in the Retail Executive Dashboard, outlining the business rationale, design principles, and best practices.

---

## 1. Sales Trend View

* **Business Question Answered:** How are sales and profit changing over time? Are there seasonal patterns or specific months where growth accelerated or declined?
* **Chart Type Selected:** Combo Chart (Line Chart for Sales and Bar Chart for Profit) over a continuous monthly timeline.
* **Appropriateness:** A line chart is the industry standard for showing continuous time-series data. It helps viewers identify trends, slopes, and growth rates. Overlaying profit as a bar chart allows immediate comparison between revenue volume and net profitability.
* **Field Mapping:**
  - **X-Axis (Columns):** `order_date` (truncated to Year-Month, continuous)
  - **Y-Axis (Rows):** `SUM(sales)` and `SUM(profit)` on a shared axis
  - **Color:** `sales` represented by Steel Blue (`#2980b9`) line, `profit` represented by Forest Green (`#27ae60`) bars.
  - **Label:** Highlighted labels on peak months.
* **Design Principle Applied:** Temporal continuity and visual hierarchy. Using different geometries (lines vs. bars) clearly separates the two metrics.
* **Mistake Avoided:** Avoided dual-axis charts with different scales, which can confuse viewers about the relative size of sales and profit. A shared axis or clear side-by-side layouts keep the relationship accurate.

---

## 2. Regional Performance View

* **Business Question Answered:** Which geographic regions perform best in terms of revenue and profit margins? Are there underperforming areas that require local marketing?
* **Chart Type Selected:** Side-by-Side Bar Chart (Sales Volume vs. Profit Margin).
* **Appropriateness:** While a map is visually appealing, bar charts are much more effective for precise comparison. Side-by-side bars allow executives to compare regions immediately without hovering.
* **Field Mapping:**
  - **Columns:** `region`
  - **Rows:** `SUM(sales)` (Left Axis) and `[Profit Margin]` (Right Axis)
  - **Color:** Blue for Sales volume, Green for Profit Margin
  - **Labels:** Values are annotated directly on the bars (e.g., "$64.7M", "15.4%") to remove the need for gridlines.
* **Design Principle Applied:** Spatial proximity and clean alignment. Comparing sales and profit margins side-by-side shows that while the South has the highest sales, the East matches its profitability margin.
* **Mistake Avoided:** Avoided using a filled map alone, which can overemphasize geographic size (e.g., large states with low sales) and hide performance differences.

---

## 3. Category Profitability View

* **Business Question Answered:** Which product categories and sub-categories drive our profitability, and which ones represent financial drains or return risks?
* **Chart Type Selected:** Sorted Horizontal Bar Chart.
* **Appropriateness:** A horizontal bar chart is ideal for displaying categorical data with long labels (e.g., "Office Supplies - Binders"). Sorting categories by profit immediately highlights the most and least profitable items.
* **Field Mapping:**
  - **Columns (X-Axis):** `SUM(profit)`
  - **Rows (Y-Axis):** `sub_category` (nested under `category`)
  - **Color:** Color-coded based on a threshold: Green (`#27ae60`) for high profit margin (>15%), Orange (`#f39c12`) for moderate margin (10%-15%), and Crimson (`#c0392b`) for low/negative profit margin (<10%).
  - **Labels:** Direct annotation of `Profit Margin %` at the end of each bar.
* **Design Principle Applied:** Color semantics and pre-attentive processing. The use of crimson immediately draws the eye to underperforming Furniture sub-categories (Bookcases, Tables).
* **Mistake Avoided:** Avoided using a pie chart, which becomes unreadable when displaying more than 3-4 slices and does not support negative values (losses).

---

## 4. Customer Segment View

* **Business Question Answered:** How do our customer segments (Consumer, Corporate, Home Office) compare in terms of revenue and product return risks?
* **Chart Type Selected:** Dual-Axis Column and Line Chart.
* **Appropriateness:** Shows the relationship between sales volume (columns) and the risk of returns (line) across segments. It highlights that the segment with the highest margin is also the one with the highest return rate.
* **Field Mapping:**
  - **Columns (X-Axis):** `customer_segment`
  - **Rows (Y-Axis 1):** `SUM(sales)` (Bar)
  - **Rows (Y-Axis 2):** `[Return Rate]` (Line)
  - **Color:** Purple (`#9b59b6`) for segment sales, Crimson (`#c0392b`) for segment return rates.
  - **Labels:** Values annotated on both metrics.
* **Design Principle Applied:** Multi-dimensional encoding. Combining a bar chart and line chart helps executives quickly spot the contrast between high revenue and high return rates.
* **Mistake Avoided:** Avoided using separate charts on different dashboard tabs, which would make it harder to compare sales volume and return rates side-by-side.

---

## 5. Shipping & Delivery Performance View

* **Business Question Answered:** How do shipping modes impact delivery times, and at what point do shipping delays cause customer satisfaction (ratings) to drop?
* **Chart Type Selected:** Bar Chart of Shipping Modes and a Scatter Plot of Delivery Days vs. Ratings.
* **Appropriateness:** Column charts show the distribution of orders across delivery days. A trendline shows the relationship between shipping times and customer ratings.
* **Field Mapping:**
  - **Columns (X-Axis):** `delivery_days`
  - **Rows (Y-Axis):** `AVG(customer_rating)` and order count
  - **Color:** Muted Grey to Blue gradient representing delivery duration.
* **Design Principle Applied:** Cognitive load reduction. We grouped delivery times into "Shipping Delay Buckets" to simplify operational reviews for managers.
* **Mistake Avoided:** Avoided using tables with raw date differences, which require manual calculations to identify delays.

---

## 6. Discount vs. Profit View

* **Business Question Answered:** What is the relationship between the discount offered and the profitability of an order? Where is the tipping point where discounts destroy profitability?
* **Chart Type Selected:** Scatter Plot with a Highlighted Risk Zone.
* **Appropriateness:** A scatter plot is the best way to show the relationship between two continuous variables (Discount vs. Profit) across thousands of transactions.
* **Field Mapping:**
  - **X-Axis:** `discount` (percentage)
  - **Y-Axis:** `profit` (currency)
  - **Color:** Colored by product category to see if discounts affect certain categories differently.
  - **Size:** Sized by `sales` to highlight high-value orders.
  - **Reference Lines:** Vertical reference line at 30% discount to mark the risk boundary.
* **Design Principle Applied:** Visual focus. Shading the "Unprofitable Risk Area" (discounts > 30% and negative profit) immediately highlights the cost of aggressive discounting.
* **Mistake Avoided:** Avoided grouping all discount data into average bars, which would hide the individual transactions that cause losses.

---

## 7. Return Analysis View

* **Business Question Answered:** Which campaign channels and regions carry the highest return risk, and where should we adjust our return policies?
* **Chart Type Selected:** Highlight Table (Heatmap).
* **Appropriateness:** A heat map uses color intensity to draw attention to cells with high return rates, making it easy to scan across regions and campaign channels.
* **Field Mapping:**
  - **Columns:** `region`
  - **Rows:** `campaign_channel`
  - **Color:** Colored by `[Return Rate]` using a sequential Red color gradient.
  - **Labels:** `[Return Rate]` percentage in each cell.
* **Design Principle Applied:** Color intensity matching data magnitude. Higher return rates are represented by darker red cells.
* **Mistake Avoided:** Avoided using a standard text table, which forces viewers to read every number to find the highest value.
