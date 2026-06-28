# Global-Ecommerce-Sales-Dashboard

## Live Interactive Dashboard
👉 **[Launch Interactive Tableau Dashboard](https://public.tableau.com/app/profile/g.nikhila/viz/GlobalE-CommerceSalesProductPerformanceDashboard/Dashboard1)**

---

## Project Business Case
In a highly competitive retail market, executive stakeholders need immediate, clear access to transactional data to spot localized revenue surges, operational bottlenecks, and top-performing products. 

This project transforms a raw, uncleaned dataset containing over **540,000 real-world international transactions** from a UK-based online retail store into a dynamic, single-page Business Intelligence ecosystem. The final solution enables stakeholders to seamlessly transition from a macro global perspective down to specific regional timelines and product rankings with a single click.

---

## Tech Stack & Core Competencies
* **Business Intelligence Tool:** Tableau Public (Desktop Edition)
* **Data Engineering:** Advanced Feature Engineering, Field Aggregations, Geographic Role Mapping
* **Data Architecture:** Action Filters, Top-N Parameterization, Executive Visual Design

---

## Data Cleansing & Pipeline Architecture
Real-world data is inherently noisy. Before constructing any visualizations, a rigorous data cleaning pipeline was established directly in the Tableau engine to preserve metrics integrity:

1. **Transaction Integrity Filtration:** Eliminated all negative or inverse quantities (`Quantity < 1`) to remove product returns and order cancellations from baseline performance metrics.
2. **Anomalous Price Removal:** Filtered out items with a unit price of `£0.00` (`UnitPrice < 0.01`) to exclude corporate giveaways, sample entries, and data-logging errors.
3. **Feature Engineering (Custom Sales Revenue Field):** Because the raw dataset lacked a transactional total column, a custom field was engineered at the row level using the following matrix:
   $$\text{Sales Revenue} = \text{Quantity} \times \text{UnitPrice}$$
4. **Geographic Coordinate Activation:** Reconfigured plain text fields into active, recognized Geographic Roles (`Country/Region`) to unlock interactive polygon choropleth map plotting.
5. **Data Load Optimization:** Handled a severe system constraint involving an overlay of 11,000+ individual inventory codes by deploying a localized Top-10 dynamic parameter filter based on cumulative revenue sum.

---

## Dashboard Layout & User Experience Grid
The workspace follows an executive-level reading pattern, distributing cognitive load logically into four distinct structural quadrants:

* **Top Left:** High-Level Sales KPI Card displaying an absolute macro summary of currency throughput (`Total Revenue`).
* **Top Right:** Continuous Month-Over-Month Time Series Line Chart (`Monthly Sales Revenue Trends`) mapping organizational growth velocity.
* **Bottom Left:** Global Choropleth Fill Map (`Global Sales Distribution`) highlighting macro geographic revenue clusters.
* **Bottom Right:** Horizontal Sorted Bar Chart (`Top 10 Products by Revenue`) immediately isolating top-grossing inventory items.

### Interactive Cross-Filtering ("The Magic Step")
By embedding unidirectional dynamic action filters into both the **Global Sales Map** and the **Top Products Bar Chart**, a viewer can click on any individual country (e.g., France, Germany) or specific product. The entire dashboard instantly recalculates, slicing the timeline and KPIs down to that exact parameter in real time.

---

## Key Strategic Insights
* **Market Concentration:** The United Kingdom represents the definitive primary driver of overall volume, capturing a dominant share of total organizational revenue.
* **Operational Overhead Indicators:** High-revenue transactional strings like `DOTCOM POSTAGE` populate the absolute highest ranks of the product performance metrics, flagging major shipping fees as a primary operational impact element.

---
*Developed as a portfolio-ready demonstration of end-to-end business intelligence engineering, structural design, and data pipeline integrity.*
