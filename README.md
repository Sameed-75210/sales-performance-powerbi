# 📊 Sales Performance Dashboard — Microsoft Fabric & Power BI

![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-117865?style=flat-square&logo=microsoft&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Dataflow Gen2](https://img.shields.io/badge/Dataflow_Gen2-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Direct Lake](https://img.shields.io/badge/Direct_Lake-117865?style=flat-square&logo=microsoft&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black)

A multi-page sales analytics dashboard that gives leadership one place to track units sold, gross and net sales, discounts, cost of goods and profit, with drill-downs by country, period, product and customer segment.

> **Note:** this is a portfolio project built on synthetic (fake) sales data.

---

## 📋 Project overview

Sales reporting is often spread across separate spreadsheets, with no single source of truth for revenue, discounts, costs and profit. This dashboard brings it together in one model and lets a business user move from a company-wide summary down to a single product, country or segment in a couple of clicks.

The report was first built in Power BI with Power Query, and later **re-platformed to Microsoft Fabric**: data now lands in a Lakehouse through Fabric Data Pipelines and Dataflow Gen2, and Power BI reads it through a **Direct Lake** semantic model.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Sales source files] -->|Fabric Data Pipeline| B[(Lakehouse<br/>raw tables)]
    B -->|Dataflow Gen2<br/>clean & shape| C[(Lakehouse<br/>star schema)]
    C -->|Direct Lake| D[Semantic model<br/>DAX measures]
    D --> E[Power BI report<br/>5 pages]
```

---

## 📑 Report pages

| Page | What it shows |
|---|---|
| **Home** | Landing page with headline KPIs (units sold, net sales, cost of goods, net profit) and navigation |
| **By Country** | Sales, COGS and profit margin compared across countries |
| **By Period** | Sales, discount and profitability trends over time |
| **By Product** | Product performance, with top and bottom performers |
| **By Segment** | Performance by customer type (Government, Enterprise, SMB and others) |

### Screenshots

| By Country | By Period |
|---|---|
| ![By Country](images/02-by-country.png) | ![By Period](images/03-by-period.png) |
| **By Product** | **By Segment** |
| ![By Product](images/04-by-product.png) | ![By Segment](images/05-by-segment.png) |

---

## 🧮 Data model and measures

- **Star schema** with a sales fact table and dimensions for date, country, product and customer segment
- **DAX measures** for gross and net sales, discounts, COGS, profit, **profit margin %** and **year-over-year growth**
- Slicers, bookmarks and drill-through for easy navigation between summary and detail

---

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Ingestion | Fabric Data Pipelines |
| Transformation | Dataflow Gen2 (Power Query) |
| Storage | Fabric Lakehouse (Delta tables) |
| Semantic model | Direct Lake, DAX |
| Reporting | Power BI |

---

## 👤 Author

**Muhammad Sameed** · Data Engineer · Microsoft Certified DP-700 & DP-600
[LinkedIn](https://www.linkedin.com/in/muhammadsameed75210) · [GitHub](https://github.com/Sameed-75210)
