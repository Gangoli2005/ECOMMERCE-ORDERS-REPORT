# Quick-Commerce Hyperlocal Delivery Operations & E-Commerce Analytics

End-to-end operational, financial, and SLA performance analysis of a hyperlocal quick-commerce platform across six major Indian metro cities, combining a multi-tab Excel analytical model with an interactive two-page Power BI dashboard.

---

## Project Overview

Quick-commerce platforms rely on sub-15-minute fulfillment from hyperlocal dark stores, making last-mile efficiency, weather resilience, and category margin management critical to profitability. This project analyzes **1,200 hyperlocal orders** spanning **January 2026 – October 2026** across **24 dark stores** and **23 zones** to evaluate revenue drivers, gross profitability, SLA compliance bottlenecks, and customer satisfaction.

---

## Repository Structure

```text
├── Project1_QuickCommerce_Delivery_Operations_2026.xlsx   # Raw dataset, KPI summary, and pivot tables
├── ECOMMERCE ORDERS REPORT.pbix                           # Interactive 2-page Power BI report
└── README.md                                              # Project documentation
```

---

## Dataset Architecture (`Project1_QuickCommerce_Delivery_Operations_2026.xlsx`)

The Excel workbook is organized into three functional worksheets:

1. **`Orders_Data` (1,200 rows × 23 columns):** Transaction-level operational and financial records covering:
   * **Order & Customer Metadata:** `Order_ID`, `Order_Date`, `Order_Hour` (06:00–23:00), `Customer_ID` (416 unique customers), `Payment_Mode` (`UPI`, `Credit Card`, `Debit Card`, `Wallet`, `COD`).
   * **Geography & Fulfillment:** `City` (`Bengaluru`, `Mumbai`, `Hyderabad`, `Delhi NCR`, `Chennai`, `Pune`), `Dark_Store_Zone`, `Dark_Store_ID`, `Delivery_Distance_Km` (0.6–5.2 km).
   * **Product & Financials:** `Product_Category` (`Fresh Produce`, `Snacks & Beverages`, `Dairy & Bakery`, `Personal Care`, `Home & Kitchen`, `Electronics & Accessories`), `Quantity`, `Unit_Price_INR`, `Discount_Pct` (0%–20%), `Category_Margin_Pct` (15%–32%), `Net_Revenue_INR`, `Gross_Profit_INR`.
   * **Logistics & Experience:** `SLA_Target_Mins` (15 mins), `Actual_Delivery_Mins`, `Delivery_Delay_Mins`, `SLA_Status` (`On-Time`, `Delayed`, `Cancelled`), `Weather_Condition` (`Clear`, `Cloudy`, `Light Rain`, `Peak Traffic`, `Heavy Rain`), `Order_Status`, `Customer_Rating` (1–5).
2. **`Executive_Summary`:** Formula-driven KPI scorecard benchmarking actual performance against business targets alongside category-level revenue, gross profit, and delay breakdowns.
3. **`pivot tables`:** Multi-dimensional cross-tabulations analyzing customer distribution by city, gross profit by city and category, order volume by payment mode, customer rating distributions, and SLA/order status counts.

---

## Key Analytical Insights

* **Top-Line Financial Performance:** Generated **₹13,86,718.57** in Net Revenue (vs. ₹8,50,000 target) and **₹3,00,941.07** in Gross Profit (vs. ₹2,00,000 target), achieving a **21.7% overall gross margin** and an Average Order Value (AOV) of **₹1,189.30** on delivered orders.
* **Category Revenue vs. Margin Dynamics:**
  * **Electronics & Accessories** leads Net Revenue at **₹3,55,630.20** (75 orders) with the fewest delays (44).
  * **Snacks & Beverages** generates the highest Gross Profit at **₹69,423.03** (₹2,67,011.66 revenue), followed by **Fresh Produce** at **₹59,964.32** (₹2,72,565.16 revenue).
* **Geographic Concentration:** **Bengaluru** is the highest-performing market with **339 orders** (28.3% of volume) and **₹89,448.09** in gross profit, followed by **Mumbai** (236 orders; ₹57,176.93 profit) and **Delhi NCR** (204 orders; ₹54,765.66 profit).
* **SLA & Delivery Bottlenecks:** Out of 1,200 total orders, **1,166 were delivered** (2.83% cancellation rate), with **653 On-Time** (54.4% overall / 56.0% of delivered orders) and **513 Delayed** against the strict 15-minute SLA target. Average delivery time across delivered orders is **15.17 minutes**, contributing to a **3.47 / 5.00** average customer rating.
* **Digital Payment Dominance:** **UPI** accounts for **59.1%** of all transactions (709 orders), followed by Credit Cards (186) and Debit Cards (122), while Cash on Delivery (COD) represents just 5.8% (69 orders).

---

## Power BI Dashboard (`ECOMMERCE ORDERS REPORT.pbix`)

The Power BI report features a dark/modern Fluent-themed executive layout split across two analytical views:

### Page 1: Financial & Customer Overview (`REPORT 1`)
* **Executive KPI Cards:** Total Customers (416), Total Cities (6), Total Revenue (₹1.39M), and Total Profit (₹300.94K).
* **Profitability & Revenue Breakdown:** Column and clustered column charts comparing Total Profit and Total Revenue across `Product_Category` and `City`.
* **Customer & Pricing Mix:** Clustered bar chart of customer count by city, pie chart of unit price distribution by category, and a donut chart tracking customer rating segments.

### Page 2: Logistics, Operations & Order Trends (`REPORT 2`)
* **Delivery & Weather Impact:** Clustered bar charts analyzing order volume by `Delivery Status` (`On-Time`, `Delayed`, `Cancelled`) and `Weather_Condition`.
* **Hourly Demand Curve:** Line chart tracking order volume across `Order_Hour` to identify peak fulfillment windows.
* **Zone, Discount & Payment Mix:** Pie charts breaking down customers by `Dark_Store_Zone` and discount distribution by `Product_Category`, paired with a column chart of orders by `Payment_Mode`.

---

## Tools & Skills Demonstrated

* **Microsoft Excel:** Data modeling, dynamic KPI formulas, multi-dimensional Pivot Tables, SLA variance tracking.
* **Microsoft Power BI:** Interactive report design, multi-page visual storytelling, custom themes, KPI cards, and cross-filtering.
* **Domain Analytics:** Hyperlocal logistics, SLA compliance tracking, unit economics, and category margin optimization.

---

## How to Use

1. Clone or download this repository:
   ```bash
   git clone https://github.com/gangoli2005/<your-repo-name>.git
   ```
2. Open `Project1_QuickCommerce_Delivery_Operations_2026.xlsx` in Microsoft Excel to inspect the 1,200-row dataset, executive KPI formulas, and pivot tables.
3. Open `ECOMMERCE ORDERS REPORT.pbix` in **Power BI Desktop** to interact with the two-page dashboard and filter metrics by city, category, weather, and payment mode.

---

## Author

**Chinakampalle Gangoli**  
*Data Analyst | Python • SQL • Power BI • Excel*  
[Portfolio](https://gangoli2005.github.io/My_portfolio/) • [GitHub](https://github.com/gangoli2005)