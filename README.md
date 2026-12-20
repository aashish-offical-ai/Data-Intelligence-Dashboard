<div align="center">

# 📊 Data Intelligence Dashboard

### Turning Excel Data into Business Insights

**An Excel-based analytics project for exploring sales, customers, products, and regional performance.**

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-2563EB?style=for-the-badge)
![Transactions](https://img.shields.io/badge/Transactions-250-7C3AED?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge)

</div>

---

## 📑 Contents

- [About the Project](#-about-the-project)
- [Dashboard Preview](#-dashboard-preview)
- [Workbook Structure](#-workbook-structure)
- [Dataset Overview](#-dataset-overview)
- [Key Insights](#-key-insights)
- [Analysis & Excel Techniques](#-analysis--excel-techniques)
- [How to Use](#-how-to-use)
- [Repository Structure](#-repository-structure)
- [Project Objective](#-project-objective)

---

## 🚀 About the Project

**Data Intelligence Dashboard** is a Microsoft Excel business intelligence project built to turn transaction-level data into meaningful business information.

The workbook explores sales performance, customer purchasing behaviour, product contribution, regional performance, and revenue trends. It combines an executive dashboard with detailed analysis sheets, visualizations, and what-if/regression work.

## 📸 Dashboard Preview

> Add screenshots captured from the actual Excel workbook to the `Images` folder. The image links below use the existing folder name `Images` (capital **I**) in your GitHub repository.

<div align="center">

### Executive Dashboard

<img src="Images/dashboard.png" alt="Data Intelligence Dashboard" width="95%">

</div>

### Analysis Screenshots

| Customer Analysis | Product Analysis |
|:---:|:---:|
| <img src="Images/customer-analysis.png" alt="Customer Analysis" width="100%"> | <img src="Images/product-analysis.png" alt="Product Analysis" width="100%"> |

<div align="center">

### Regional Analysis & Visualizations

<img src="Images/regional-analysis.png" alt="Regional Analysis" width="85%">

<img src="Images/visualizations.png" alt="Excel Visualizations" width="85%">

</div>

*Only add the screenshot files that you actually upload. The Final Report is text-based, so a separate screenshot is not required.*

## 🗂️ Workbook Structure

| Worksheet | What it contains |
|---|---|
| `Dashboard` | Executive-level summary and visual overview |
| `Final Report` | Written business findings and recommendations |
| `Raw_data` | Transaction-level source data |
| `Analysis` | Overall transaction and revenue metrics |
| `Customer_analysis` | Customer spending, transaction count, units, average order value and value tiers |
| `Product_Analysis` | Product and category performance |
| `Regional_Analysis` | Revenue, transactions, units and revenue share by region |
| `What-If & Regression` | Scenario modelling, Goal Seek guidance and regression metrics |
| `Visualizations` | Charts and visual summaries |

## 📊 Dataset Overview

The workbook's report describes the dataset as follows:

| Metric | Value |
|---|---:|
| Transactions | **250** |
| Unique customers | **50** |
| Products | **10** |
| Regions | **5** |
| Date range | **11 Apr 2024 – 11 Apr 2025** |
| Total recorded revenue | **$229,192.47** |
| Average transaction value | **$916.77** |

The raw data includes transaction IDs, dates, customer and product details, categories, quantities, unit prices, payment methods, regions, customer segments, and calculated values.

## 🔍 Key Insights

The `Final Report` worksheet highlights the following findings:

- 🏆 **Top customer:** Mark Carter (CUST025) — **$15,659.65** recorded spend.
- 💻 **Top product by revenue:** Laptop — **$67,499.25**.
- 📦 **Most frequent product:** Bookshelf — **35 transaction records**.
- 🌏 **Leading region:** East — **$59,288.39** in revenue (25.9%).
- 🧾 **Category revenue:**
  - Electronics — **$171,756.05**
  - Furniture — **$49,097.68**
  - Appliances — **$8,338.74**

These are findings from the workbook's dataset and should be interpreted within its sample data.

## 🧠 Analysis & Excel Techniques

The workbook demonstrates formula-based analysis and reporting using:

- **Aggregation:** `SUM`, `AVERAGE`, `SUMIF`
- **Counting:** `COUNTA`, `COUNTIF`
- **Logic & error handling:** `IF`, `IFERROR`
- **Text functions:** `LEFT`, `MID`, `FIND`
- **Lookup & ranking:** `INDEX`, `MATCH`, `LARGE`
- **Advanced calculations:** `SUMPRODUCT`
- **Statistical analysis:** slope, intercept, R-squared and correlation
- **Scenario analysis:** Base Case, Optimistic and Conservative scenarios
- **What-If Analysis:** Goal Seek workflow

## 🧭 How to Use

1. Download or clone this repository.
2. Open `Data Intelligence Dashboard.xlsx` in Microsoft Excel.
3. If the workbook opens in Protected View, select **Enable Editing** if you trust the file.
4. Allow Excel to calculate formulas. If needed, select **Formulas → Calculate Now**.
5. Begin with the `Dashboard` and `Final Report` worksheets.
6. Explore the remaining sheets for detailed customer, product, regional, and scenario analysis.

> **Compatibility:** Microsoft Excel is recommended for viewing the workbook and recalculating its formulas and charts. Results may vary in other spreadsheet applications.

## 📁 Repository Structure

```text
Data-Intelligence-Dashboard/
│
├── Data Intelligence Dashboard.xlsx
├── README.md
│
└── Images/
    ├── dashboard.png
    ├── customer-analysis.png
    ├── product-analysis.png
    ├── regional-analysis.png
    └── visualizations.png
```

Make sure the image filenames and capitalization match the paths used in this README. GitHub paths are case-sensitive.

## 🎯 Project Objective

The objective of this project is to demonstrate how Microsoft Excel can support data cleaning, formula-driven analysis, performance tracking, scenario modelling, and clear communication of business insights.

---

<div align="center">

**⭐ If you find this project useful, consider starring the repository.**

*Built with Microsoft Excel · Data Analysis · Business Intelligence*

</div>
