<div align="center">

# 📊 Data Intelligence Dashboard

### Excel-Based Sales, Customer & Product Analytics

A formula-driven Excel analytics project that transforms transaction-level sales data into business insights through customer, product, regional, and revenue analysis.

![Excel](https://img.shields.io/badge/Microsoft_Excel-Data_Analytics-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Project](https://img.shields.io/badge/Project-Data_Intelligence-2563EB?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Records-250-7C3AED?style=for-the-badge)

</div>

---

## 📌 Project Overview

**Data Intelligence Dashboard** is an Excel-based business intelligence and data analysis project built around customer transaction data from **April 2024 to April 2025**.

The workbook provides an executive dashboard and supporting analysis sheets to explore sales performance, customer value, product performance, regional revenue, and monthly trends. It also includes what-if scenario modelling and a linear regression section.

## 📂 Workbook Structure

| Worksheet | Description |
|---|---|
| `Dashboard` | Executive overview with key performance indicators and visual summaries |
| `Final Report` | Business insights and recommended actions |
| `Raw_data` | Transaction-level source data and calculated/helper fields |
| `Analysis` | Overall transaction and revenue metrics |
| `Customer_analysis` | Customer spending, transaction count, units, average order and value tiers |
| `Product_Analysis` | Product and category performance |
| `Regional_Analysis` | Revenue, transactions, units and revenue share by region |
| `What-If & Regression` | Scenario modelling, Goal Seek guidance and linear regression metrics |
| `Visualizations` | Collection of charts and visual summaries |

## 📈 Dataset at a Glance

The workbook's report describes the dataset as follows:

| Metric | Value |
|---|---:|
| Transactions | 250 |
| Unique customers | 50 |
| Products | 10 |
| Regions | 5 |
| Date range | 11 Apr 2024 – 11 Apr 2025 |
| Total recorded revenue | $229,192.47 |
| Average transaction value | $916.77 |

The raw-data sheet contains transaction details such as transaction ID, date, customer, product, category, quantity, unit price, payment method, region, customer segment, total amount, and additional calculated fields.

## 💡 Key Business Insights

The `Final Report` worksheet highlights these findings from the supplied dataset:

- **Top customer:** Mark Carter (CUST025), with recorded spend of **$15,659.65**.
- **Top product by revenue:** Laptop, generating **$67,499.25**.
- **Most frequent product:** Bookshelf, with **35 transaction records**.
- **Leading region:** East, with **$59,288.39** in revenue (25.9% of total).
- **Category revenue:** Electronics — **$171,756.05**; Furniture — **$49,097.68**; Appliances — **$8,338.74**.

These are descriptive findings from this workbook's dataset, not forecasts or guarantees of future performance.

## 🧮 Excel Skills & Functions Used

The workbook uses formula-driven analysis, including:

- `SUM` and `AVERAGE` for revenue and average-value calculations
- `COUNTA` and `COUNTIF` for transaction and customer counts
- `SUMIF` for customer, product, category and regional aggregation
- `IF` and `IFERROR` for conditional calculations
- `LEFT`, `MID` and `FIND` for text extraction
- `INDEX`, `MATCH` and `LARGE` for ranking/lookups
- `SUMPRODUCT` and `COUNTIF` for distinct-customer calculations
- Regression metrics including slope, intercept, R-squared and correlation
- What-If Analysis and Goal Seek workflow

## 📊 Analysis Areas

### 1. Sales & Transaction Analysis
Summarizes total revenue, transaction count, units sold and average transaction value.

### 2. Customer Analysis
Compares customer spending and purchase activity, calculates average order value, and assigns High, Medium or Standard value tiers.

### 3. Product & Category Analysis
Evaluates product revenue, units sold, transaction frequency and category contribution.

### 4. Regional Analysis
Compares five regions using revenue, transaction count, units sold, average order value and revenue share.

### 5. What-If & Regression
Includes Base Case, Optimistic and Conservative revenue scenarios, a Goal Seek walkthrough, and monthly revenue regression metrics.

## 🛠️ How to Use

1. Download or clone this repository.
2. Open `Data Intelligence Dashboard.xlsx` in Microsoft Excel.
3. Enable editing if Excel opens the workbook in Protected View.
4. Allow formulas to recalculate. If required, use **Formulas → Calculate Now**.
5. Start with the `Dashboard` and `Final Report` sheets.
6. Explore the analysis worksheets for detailed customer, product and regional breakdowns.

> **Note:** Microsoft Excel is recommended for viewing and recalculating the workbook's formulas and charts. Some formula results may display differently in other spreadsheet applications.

## 🖼️ Screenshots

Add screenshots from the actual workbook to your GitHub repository and update the paths below.

| Executive Dashboard | Final Business Report |
|---|---|
| `![Dashboard](images/dashboard.png)` | `![Final Report](images/final-report.png)` |

| Customer Analysis | Product & Regional Analysis |
|---|---|
| `![Customer Analysis](images/customer-analysis.png)` | `![Product and Regional Analysis](images/product-regional-analysis.png)` |

Suggested repository structure:

```text
Data-Intelligence-Dashboard/
│
├── Data Intelligence Dashboard.xlsx
├── README.md
└── images/
    ├── dashboard.png
    ├── final-report.png
    ├── customer-analysis.png
    └── product-regional-analysis.png
```

## 🎯 Project Purpose

This project demonstrates how Microsoft Excel can be used for structured data analysis, formula-based reporting, business performance monitoring, and communicating insights through dashboards and visualizations.

## 👤 Author

**Your Name**

Add your GitHub profile or contact details here.

---

<div align="center">

**If you find this project useful, consider giving the repository a ⭐**

Made with Microsoft Excel

</div>
