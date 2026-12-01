# Amazon India Sales Dashboard

## Project Overview

The Amazon India Sales Dashboard is an interactive Microsoft Power BI report designed to analyze sales performance across key business dimensions. It presents summary KPIs and visual insights to support business performance monitoring and decision-making.

## Dashboard Features

The report contains the following visuals:

* **Total Sales (INR):** Sum of the `Total\_Sales\_INR` field.
* **Total Orders:** Overall order count measure.
* **Total Units Sold:** Overall units-sold measure.
* **Total Profit:** Overall profit measure.
* **Monthly Sales Trend:** Monthly aggregation of sales using `Order\_Date`.
* **Sales by Product Category:** Sales distribution across product categories.
* **Geographic Sales Map:** Geographic view using `Ship\_State`.
* **Category Filter:** Slicer to filter the report by `Category`.
* **Sales by Payment Method:** Sales comparison by `Payment\_Method`.
* **Products by Quantity Sold:** Quantity comparison by `Product`.

## Tools and Technologies

* Microsoft Power BI Desktop
* Power Query / Power BI data model
* DAX measures (where defined in the report)

## Data

The report uses a data model/table named `AmazonSales`. Fields referenced by the visuals include:

`Total\_Sales\_INR`, `Total Orders`, `Total Units Sold`, `Total Profit`, `Order\_Date`, `Category`, `Ship\_State`, `Payment\_Method`, `Product`, and `Quantity`.

The Power BI `.pbix` file contains the report and its embedded data model. A separate CSV/XLSX dataset is not included in this submission package.

## How to Open

1. Download `Amazon\_India\_Sales\_Dashboard.pbix`.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI requests data-source credentials or a refresh, follow the prompts for the original data source.
4. Use the Category slicer and interact with the visuals to explore the report.

## Submission Contents

* `Amazon\_India\_Sales\_Dashboard.pbix` — Power BI report.
* `README.md` — Project description and usage instructions.

