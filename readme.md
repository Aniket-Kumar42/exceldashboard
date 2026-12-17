# Store Data Analysis — Interactive Excel Dashboard





An interactive Microsoft Excel dashboard built to analyze retail store performance across **31,047 orders** and **₹21.18M (₹2.12 Crore)** in total sales. Using Pivot Tables, dynamic charts, and connected slicers, this project turns raw transactional data into actionable insights on monthly revenue trends, customer demographics, regional demand, order fulfillment, and marketplace channel performance.

## Dashboard Preview

> Replace the path below with a screenshot of your Excel dashboard (e.g., `assets/dashboard.png`) once uploaded to the repository.

```markdown
![Store Data Analysis Dashboard](assets/dashboard.png)
```

The consolidated **Dashboard Analysis On Store Data** view combines six linked Pivot Charts with three interactive slicers (**Channel**, **Month**, and **Category**) so users can slice sales and order metrics dynamically without writing formulas.

## Dataset Overview

- **Source File:** [cleanedrawdata.xlsx](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FAniket-Kumar42%2Fexceldashboard%2Fblob%2Fmain%2Fcleanedrawdata.xlsx)
- **Scope:** Simulated Indian retail e-commerce dataset covering a full 12-month cycle (January–December) across 7 online sales channels and multiple apparel categories.

| Field | Description |
| :--- | :--- |
| `Order ID` | Unique identifier for each customer transaction |
| `Order Date` | Transaction date, grouped by month (`Jan`–`Dec`) for trend analysis |
| `Amount` | Order revenue value (in ₹) |
| `Order Status` | Fulfillment state (`Delivered`, `Returned`, `Cancelled`, `Refunded`) |
| `State` | Customer delivery state across India |
| `Channel` | Sales marketplace (`Amazon`, `Myntra`, `Flipkart`, `Ajio`, `Nalli`, `Meesho`, `Others`) |
| `Category` | Product line (`Blouse`, `Bottom`, `Ethnic Dress`, `Kurta`, `Saree`, etc.) |
| `Gender` | Customer gender (`Women`, `Men`) |
| `Age Group` | Customer demographic bracket (`Adult`, `Teenager`, `Senior`) |

## Key Insights & Analysis Results

### 1. Monthly Sales vs. Orders
- **Pivot Setup:** `Month` (Rows) vs. `Sum of Amount` and `Count of Order ID` (Values), visualized as a dual-axis combo chart.
- **Finding:** Revenue and order volume track closely throughout the year, peaking in **March** (~₹1.93M and ~2,820 orders), showing a secondary uptick in **August** (~₹1.80M), and tapering in **November–December** (~₹1.62M).

### 2. Sales by Gender (Men vs. Women)
- **Pivot Setup:** `Gender` (Rows) vs. `Sum of Amount` (Values).
- **Finding:** Women drive nearly two-thirds (**64.05%**) of total store revenue.

| Gender | Total Sales (₹) | Share of Revenue |
| :--- | ---: | ---: |
| Women | 13,562,773 | 64.05% |
| Men | 7,613,604 | 35.95% |
| **Total** | **21,176,377** | **100.00%** |

### 3. Order Status Breakdown
- **Pivot Setup:** `Order Status` (Rows) vs. `Count of Order ID` (Values).
- **Finding:** Fulfillment reliability is strong, with **92%** of all orders successfully delivered and only **8%** resulting in returns, cancellations, or refunds.

| Order Status | Order Count | Share of Orders |
| :--- | ---: | ---: |
| Delivered | 28,641 | 92% |
| Returned | 1,045 | 3% |
| Cancelled | 844 | 3% |
| Refunded | 517 | 2% |
| **Total** | **31,047** | **100%** |

### 4. Top 10 States by Sales
- **Pivot Setup:** `State` (Rows, sorted descending with a Top-10 filter) vs. `Sum of Amount` (Values).
- **Finding:** **Maharashtra**, **Karnataka**, and **Uttar Pradesh** lead regional revenue, each surpassing ₹2.1M in sales.

| Rank | State | Total Sales (₹) |
| :---: | :--- | ---: |
| 1 | Maharashtra | 2,990,221 |
| 2 | Karnataka | 2,646,358 |
| 3 | Uttar Pradesh | 2,104,659 |
| 4 | Telangana | 1,712,439 |
| 5 | Tamil Nadu | 1,678,877 |
| 6 | Delhi | 1,266,328 |
| 7 | Kerala | 1,008,940 |
| 8 | West Bengal | 922,444 |
| 9 | Andhra Pradesh | 918,499 |
| 10 | Haryana | 813,320 |

### 5. Orders by Gender and Age Group
- **Pivot Setup:** Matrix Pivot Table with `Age Group` (Rows), `Gender` (Columns), and `% of Count of Order ID` (Values).
- **Finding:** **Adult Women (34.59%)** represent the single largest customer segment, followed by **Teenage Women (21.13%)**. Overall, Adults account for half (**50.06%**) of all orders.

| Age Group | Men (%) | Women (%) | Group Total (%) |
| :--- | ---: | ---: | ---: |
| Adult | 15.47% | 34.59% | 50.06% |
| Teenager | 9.20% | 21.13% | 30.33% |
| Senior | 5.91% | 13.70% | 19.61% |

### 6. Sales Channel Performance
- **Pivot Setup:** `Channel` (Rows) vs. `% of Count of Order ID` (Values), visualized as a doughnut chart.
- **Finding:** The top three marketplaces—**Amazon (35.5%)**, **Myntra (23.4%)**, and **Flipkart (21.6%)**—generate **80.5%** of total order volume.

| Channel | Share of Orders |
| :--- | ---: |
| Amazon | 35.5% |
| Myntra | 23.4% |
| Flipkart | 21.6% |
| Ajio | 6.2% |
| Nalli | 4.8% |
| Meesho | 4.5% |
| Others | 4.1% |

## Excel Tools & Techniques Used

- **Pivot Tables:** Dynamic aggregation (`SUM`, `COUNT`, and `% of Grand Total`) across six analytical worksheets.
- **Pivot Charts:** Combo chart (Sales vs. Orders), 3D Column chart (Men vs. Women), Pie chart (Order Status), Horizontal Bar chart (Top 10 States), Stacked Column chart (Gender & Age Group), and Doughnut chart (Channels).
- **Interactive Slicers:** Linked **Channel**, **Month**, and **Category** slicers for real-time cross-filtering.
- **Date Grouping & Top-N Filtering:** Monthly date grouping on `Order Date` and descending Top-10 value filtering on `State`.
- **Conditional Formatting:** Visual highlighting of key performance figures.

## How to Use

1. Clone this repository or download the workbook directly:
   ```bash
   git clone https://github.com/Aniket-Kumar42/exceldashboard.git
   ```
2. Open `cleanedrawdata.xlsx` (or the dashboard workbook) in **Microsoft Excel** (2016 or later recommended).
3. Navigate to the **Dashboard** sheet and use the **Channel**, **Month**, and **Category** slicers to filter all charts interactively.
4. Click **Clear Filter** on any slicer to reset the view to the full dataset.

## Future Scope

- **Live Data Integration:** Connect the workbook to external databases or APIs via Power Query for automated refreshes.
- **BI Tool Migration:** Extend the dashboard into Power BI or Tableau for web sharing and deeper drill-through interactivity.
- **Predictive Analytics:** Incorporate Excel `FORECAST` / `TREND` functions or VBA macros for demand forecasting.
- **Expanded Dimensions:** Add profit margin, discount impact, and multi-year comparisons as richer datasets become available.

## References

- [Microsoft Office Support — Create a PivotTable to Analyze Worksheet Data](https://www.google.com/search?q=https%3A%2F%2Fsupport.microsoft.com)
- [Excel Campus — Pivot Table Tutorial for Beginners](https://www.google.com/search?q=https%3A%2F%2Fwww.excelcampus.com)
- [Chandoo.org — Dashboard Design and Excel Visualization Tutorials](https://www.google.com/search?q=https%3A%2F%2Fchandoo.org%2Fwp%2Fexcel-dashboards%2F)

## Author

- **Aniket Kumar** — B.Tech CSE, Lovely School of Computer Science and Engineering, Lovely Professional University, Phagwara, Punjab
- **Course:** INT217 — Introduction to Data Management (Jan–Apr 2025)
- **Project Guide:** Ms. Nidhi Arora
- **GitHub:** [@Aniket-Kumar42](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FAniket-Kumar42)
