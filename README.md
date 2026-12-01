<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/header-dark.svg">
  <img src=".github/readme/header-light.svg" width="100%" alt="Project header">
</picture>

<sub><a href="#overview">Overview</a> · <a href="#dashboard-views">Views</a> · <a href="#revenue--orders">Insights</a> · <a href="#data-model">Data model</a> · <a href="#tech-stack">Tech stack</a> · <a href="#how-to-use">How to use</a></sub>

</div>

## Overview

An interactive Power BI report on AdventureWorks sales across products, customers, categories and regions. It presents the main KPIs and the visuals behind them to support data-driven decisions.

| Total revenue | Total profit | Orders | Return rate |
| :---: | :---: | :---: | :---: |
| **$24.9M** | **$10.5M** | **25.2K** | **2.2%** |

Latest month: revenue **$1.83M** (+3.31%), orders **2,146** (-0.88%), returns **166** (+1.78%).

## Dashboard views

<img src="images/exec-dashboard.png" width="100%" alt="Executive dashboard">

<table>
<tr>
<td width="50%"><b>Regional map</b><br><img src="images/map.png" alt="Regional sales map"></td>
<td width="50%"><b>Product detail</b><br><img src="images/product-detail.png" alt="Product detail"></td>
</tr>
<tr>
<td colspan="2"><b>Customer detail</b><br><img src="images/customer-detail.png" alt="Customer detail"></td>
</tr>
</table>

## Revenue & orders

- Revenue has trended steadily upward since January 2020.
- Orders by category: Accessories 17K, Bikes 13.9K, Clothing 7K.
- Top products by orders: Water Bottle 30 oz., Sport Helmets (red, blue, black) and Road Tire Tube.
- Most ordered product type: Tires and Tubes. Most returned: Shorts.

## Regional sales

An interactive map highlights performance in North America (highest: United States), Europe (UK, Germany, France) and the Pacific (Australia), with filter buttons to jump between continents.

## Product performance

Example: **Water Bottle 30 oz.**

- Monthly orders 404 against a target of 438.
- Monthly revenue $4,067 against a target of $4,292.
- Monthly profit $2,546.
- A price adjustment slider and metrics for orders, revenue, profit, returns and return %.
- Profit grew 230.3% between June 2021 and June 2022.

## Customer analysis

- 17.4K unique customers, with an average revenue of $1,431 per customer.
- Top customer: Mr. Maurice Shan, 6 orders and $12.4K revenue.
- Demographics by income (low, average, high) and by occupation (professional, skilled manual, management).

## Data model

<img src="images/data-model.png" width="100%" alt="AdventureWorks star schema">

A star schema keeps the report fast, with relationships built on surrogate keys.

| Type | Tables |
| --- | --- |
| Fact | `Sales Data`, `Returns Data` |
| Dimension | `Calendar Lookup`, `Customer Lookup`, `Territory Lookup`, `Product Lookup`, `Product Subcategory Lookup`, `Product Category Lookup`, `Rolling Calendar` |

## Tech stack

Power BI Desktop, DAX, Power Query (M) and star schema modeling.

## How to use

1. Clone the repository.
2. Open `AdventureWorks Report_FINAL.pbix` in Power BI Desktop.
3. Connect to your data source or use sample data.
4. Adjust visuals, measures or filters as needed.

## Roadmap

- Revenue forecasting with predictive analytics
- Customer segmentation with clustering
- Inventory optimization suggestions
- Mobile-responsive layout
