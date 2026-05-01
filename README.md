# SuperStore-Sales-Analysis
# 📊 Power BI Sales & Financial Dashboard

A multi-page interactive Power BI report built as part of a data analytics assignment. The dashboard provides comprehensive insights into sales performance, profitability, cost of goods sold (COGS), and unit sold metrics — with drill-through capabilities and dynamic navigation across report pages.

---

## 📁 File

| File | Description |
|------|-------------|
| `Power_BI_Assignment.pbix` | Power BI Desktop report file |

---

## 📄 Report Pages

| Page | Description |
|------|-------------|
| **Home (Dashboard)** | Main overview page with KPI cards, combo charts, and high-level financial summary |
| **Profit** | Deep-dive into profit metrics across segments, countries, and time periods |
| **COGS** | Analysis of Cost of Goods Sold across products and regions |
| **Unit Sold** | Breakdown of units sold by category, product, and discount band |
| **Q1 – Q8** | Individual question/analysis pages (assignment exercises) |
| **Q7(1)** | Drillthrough page filtered by the West region |

---

## 📊 Visuals Used

The report makes use of a wide variety of Power BI visuals:

- **Card Visual** — KPI summary (Total Sales, COGS, Profit, Units Sold)
- **Line & Clustered Column Combo Chart** — Sales vs COGS vs Profit over time
- **Clustered Bar Chart** — Comparisons across categories/regions
- **Clustered Column Chart** — Period-wise breakdown
- **Pie Chart & Donut Chart** — Share by segment/country
- **Waterfall Chart** — Profit contribution analysis
- **Table** — Detailed tabular data views
- **Slicer** — Interactive filters (Date, Region, Segment, etc.)
- **Action Buttons & Bookmark Navigator** — Page navigation and interactivity
- **Text Boxes** — Labels and headings

---

## 🗄️ Data Sources / Tables

| Table | Description |
|-------|-------------|
| `financials` | Core financial data — Sales, COGS, Profit, Units Sold, Discounts, Segment, Country, Product, Discount Band |
| `Orders` | Order-level data — Region, Sub-Category, Category, Quantity |
| `Cal_Table` | Custom calendar/date table for time intelligence |

---

## 🔑 Key Metrics Tracked

- **Sales** — Total revenue
- **COGS** — Cost of Goods Sold
- **Profit** — Net profit (Sales − COGS)
- **Units Sold** — Volume of units sold
- **Discount** — Discount amounts and bands
- **Growth %** — Year-over-year growth
- **Last Year** — Prior year comparison baseline

---

## ⚙️ Features

- ✅ Multi-page report with bookmark-based navigation
- ✅ Drillthrough page (Q7(1)) filtered by Region = West
- ✅ Interactive slicers for Date, Region, Segment, and more
- ✅ KPI cards on the Home dashboard for quick snapshots
- ✅ Combo charts for multi-measure comparison
- ✅ Waterfall charts for contribution analysis
- ✅ Cross-filtering across all visuals

---

## 🚀 How to Open

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Clone or download this repository.
3. Open `Power_BI_Assignment.pbix` in Power BI Desktop.
4. Navigate between pages using the tabs at the bottom or the action buttons on the report canvas.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** (Microsoft Fabric schema v3.0.0)
- **DAX** — for calculated measures and time intelligence
- **Power Query (M)** — for data transformation
- **Custom Calendar Table** — for date-based filtering and comparisons

---

## 📌 Notes

- The `.pbix` file contains embedded data — no external database connection is required to view the report.
- The report was built as a structured assignment covering 8 analytical questions (Q1–Q8) plus a consolidated Home dashboard.

---

## 👤 Author

> _akankshakonde

---

## 📜 License

This project is for educational purposes only.
