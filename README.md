# Eshopp — Retail & E-Commerce Analytics

A business intelligence project developed in Microsoft Power BI to analyze retail sales, customer behavior, product performance, and website engagement.

## Project Objectives

- Monitor revenue and sales performance.
- Identify product category and brand performance.
- Analyze customer demographics and purchasing behavior.
- Explore website engagement and usage trends.
- Develop an interactive executive dashboard.

## Technologies

- Microsoft Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Relational Data Modeling
- Git and GitHub

## Project Overview

| Component | Quantity |
|---|---:|
| Report Pages | 9 |
| Visual Elements | 24 |
| Business Data Tables | 7 |
| DAX Measures | 8 |
| Calculated Columns | 4 |

## Data Preparation

Power Query was used to prepare source data for analysis, including:

- Data type conversion
- Duplicate removal
- Missing value handling
- Column splitting and merging
- Data transformation

## Data Modeling

The semantic model incorporates seven business data tables:

- Customers
- Dates
- Geographies
- Products
- Sales
- Stores
- Website Sessions

Table relationships and geographic hierarchies support cross-table analysis, filtering, and drilldown functionality.

![Data Model](screenshots/model-view.png)

## DAX Calculations

DAX measures and calculated columns were developed to support business performance analysis, including:

- Total revenue
- Total units sold
- Average customer age
- Discounted sales prices
- Session quality scores
- Order size classification
- Time-based revenue calculations

## Dashboard Preview

### Executive Dashboard

An interactive overview of key business metrics, product performance, geographic information, and website engagement.

![Executive Dashboard](screenshots/ceo-dashboard.png)

### Sales and Engagement Trends

Time-series visualizations comparing website activity, sales volume, and average discounts.

![Sales Trends](screenshots/sales-trends.png)

### Key Performance Indicators

Visualizations summarizing sales distribution, revenue by product category, and website session quality.

![KPI Report](screenshots/kpi-report.png)

### Exploratory Analysis

Visualizations examining revenue across product categories and the relationship between website session duration and pages visited.

![Exploratory Analysis](screenshots/Analysis.png)

### Product Category Rankings

Comparative analysis of product category revenue across weekdays.

![Product Category Rankings](screenshots/Rankings.png)

## Repository Structure

```text
eshopp-power-bi/
├── eshopp.Report/
├── eshopp.SemanticModel/
├── eshopp.pbip
├── screenshots/
│   ├── Analysis.png
│   ├── ceo-dashboard.png
│   ├── kpi-report.png
│   ├── model-view.png
│   ├── Rankings.png
│   └── sales-trends.png
├── .gitignore
└── README.md
```

## Getting Started

1. Clone or download the repository.
2. Open `eshopp.pbip` in Microsoft Power BI Desktop.
3. Obtain the source datasets and configure their file paths.
4. Refresh the semantic model.
5. Explore the interactive report pages.

## Dataset

The original datasets were provided through the Boot.dev Learn Power BI course and are not included in this repository.

## Project Origin

This project was completed as part of the Boot.dev Learn Power BI course within the Data Analyst learning path.