# Nigeria Real Estate Insights: Market Value and Portfolio Distribution

An interactive Microsoft Excel business intelligence dashboard analyzing 500 residential properties valued at NGN 256.40B across six major Nigerian cities: Abuja, Benin City, Enugu, Ibadan, Lagos, and Port Harcourt.

## Dashboard Preview

![Nigeria Real Estate Insights Dashboard](NIGERIA%20REAL%20ESTATE%20INSIGHTS.jpg)

## Project Overview

Real estate investors, developers, and portfolio managers need clear visibility into how property valuation, physical specifications, and listing volume vary across cities and neighborhoods. This workbook consolidates property-level records into an interactive single-screen Excel dashboard with dynamic city filtering so stakeholders can compare regional markets without manually scanning raw tables.

## Executive KPI Summary

* **Total Properties Analyzed:** 500
* **Total Portfolio Valuation:** NGN 256.40B
* **Average Property Size:** 3,620 sq ft (3.62K)
* **Average Parking Capacity:** 2 spaces per property
* **Cumulative Building Age:** 7,520 years (7.52K)
* **Average Building Age:** 15 years

## Key Analytical Findings

1. **Regional Valuation Concentration:** Lagos leads total portfolio valuation at NGN 62.63B (90 properties), followed by Port Harcourt at NGN 56.83B (97 properties) and Abuja at NGN 47.23B (75 properties). Enugu (NGN 32.95B across 86 properties), Ibadan (NGN 30.10B across 77 properties), and Benin City (NGN 26.46B across 75 properties) represent lower total valuation tiers despite comparable listing counts, reflecting higher average property values in Lagos, Port Harcourt, and Abuja.
2. **Building Type Value vs. Volume:** Detached Houses generate the highest total valuation at NGN 55.17B across 86 listings, ahead of Duplexes at NGN 49.11B (87 listings) and Semi-Detached units at NGN 44.59B (84 listings). Terraces account for the largest unit count at 89 properties (NGN 41.67B), followed by Apartments at 83 units (NGN 34.45B) and Bungalows at 69 units (NGN 30.27B).
3. **Neighborhood Hotspots:** GRA leads both listing volume (54 properties) and total neighborhood valuation (NGN 26.90B), followed by Ajah (NGN 14.55B), Lekki (NGN 13.73B), Surulere (NGN 13.59B), Ikeja (NGN 13.30B), and Eliozu (NGN 13.00B).

## Methodology and Excel Architecture

1. **Data Preparation and Standardization:** Structured 500 property records across location, city, building type, floor area (sq ft), parking spaces, building age (years), and valuation (NGN).
2. **Pivot Table Modeling:** Built dynamic summary pivot tables aggregating property counts, total valuation, and average physical metrics across cities, neighborhoods, and building categories.
3. **Interactive Filtering:** Connected a multi-select City Slicer (`Abuja`, `Benin City`, `Enugu`, `Ibadan`, `Lagos`, `Port Harcourt`) across all KPI cards and charts for instant regional drill-downs.
4. **Visual Design:** Combined KPI summary cards, horizontal bar comparisons, regional trend lines, neighborhood volume charts, and an Excel filled map visual for geographic distribution across Nigeria.

## Note on Data Quality

In the building type breakdown, two records appear under `Semi Detached` (without a hyphen) separately from the 84 records under `Semi-Detached`. Standardizing that label in the source table will merge those two entries (NGN 1.14B) into the main Semi-Detached category (NGN 45.73B across 86 units).

## Repository Contents

* `Nigeria Real Estate Insights Market Value.xlsx`: Interactive Excel workbook containing the underlying dataset, pivot tables, city slicer, and dashboard.
* `NIGERIA REAL ESTATE INSIGHTS.jpg`: High-resolution preview image of the completed dashboard.
* `README.md`: Project documentation, methodology, and findings summary.

## How to Use

1. Download `Nigeria Real Estate Insights Market Value.xlsx` from this repository.
2. Open the file in Microsoft Excel (Desktop 2019, 2021, or Microsoft 365 recommended for full Map Chart and Slicer support).
3. Click any city button in the top-right **City** slicer (or hold `Ctrl` to select multiple cities) to filter all KPIs and visuals dynamically.

## Author

Abdulmalik Tajudeen (CodeCipherHQ)  
GitHub: https://github.com/abdulmalik-ade  
LinkedIn: https://www.linkedin.com/in/abdulmalik-tajudeen-86602b38b/
