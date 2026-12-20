# Semiconductor Industry Analytics Dashboard

An interactive Power BI project exploring the semiconductor and AI chip industry across company revenue, AI chip vendors, chip models, shipments, pricing, financial performance, export controls, and global fabrication capacity.

## Dashboard Preview

### Semiconductor Industry Overview
![Semiconductor Industry Dashboard](screenshots/semiconductor-industry-overview.webp)

### AI Chip Market Analysis
![AI Chip Market Analysis Dashboard](screenshots/ai-chip-market-analysis.webp)

> Screenshots are stored in the `screenshots/` folder. Open the Power BI report for interactive filtering and drill-down.

## Dashboard Highlights

- **Industry overview:** company and vendor counts, AI chip revenue, controls, and total revenue.
- **Company revenue:** compare semiconductor company revenue.
- **Global fab capacity:** compare wafer capacity across countries.
- **AI chip market:** analyze revenue, shipments, and average selling price (ASP) by vendor.
- **Chip model performance:** explore AI chip models and vendor segments.
- **Interactive filters:** year, vendor, segment, country, and chip name.

## Data Sources

The project dataset includes these CSV files:

- `ai_chip_market.csv`
- `chip_companies_financials.csv`
- `chip_prices.csv`
- `export_controls.csv`
- `fab_capacity.csv`

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- CSV datasets
- Data visualization and business intelligence

## Repository Structure

```
Semiconductor-AI-Chips-Dashboard/
├── data/
│   ├── ai_chip_market.csv
│   ├── chip_companies_financials.csv
│   ├── chip_prices.csv
│   ├── export_controls.csv
│   └── fab_capacity.csv
├── screenshots/
│   ├── semiconductor-industry-overview.webp
│   └── ai-chip-market-analysis.webp
├── dashboard/
│   └── Total Ai Chips Dashboard.pbix
└── README.md
```

## How to Use

1. Download the `.pbix` report from the `dashboard/` folder.
2. Open it using Microsoft Power BI Desktop.
3. If Power BI asks for data locations, point the queries to the CSV files in `data/`.
4. Use the slicers to explore years, vendors, segments, countries, and chip names.

## Purpose

This project demonstrates practical skills in data modeling, data transformation, DAX measures, KPI design, interactive reporting, and analytical storytelling for the semiconductor industry.
