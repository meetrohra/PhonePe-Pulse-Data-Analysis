# PhonePe Pulse Data Visualization and Exploration

**Domain:** Fintech  
**Tools:** Power BI, Power Query, DAX, CSV, HTML dashboard preview  
**Dataset period:** 2018–2022

## Project overview
This project explores PhonePe Pulse transaction and user data through transaction KPIs, state/district comparisons, transaction-type analysis, device-brand observations, and growth trends.

## Interactive dashboard preview
Open **[index.html](index.html)** in a browser, or enable GitHub Pages to publish it as a website.

## Power BI implementation
The repository includes:
- Six cleaned fact tables: MapTransaction, MapUser, TopTransaction, TopUser, AggregatedTransaction, AggregatedUser
- Dimension tables: DimState, DimGeography, DimPeriod
- `DAX_Measures.txt` — KPI, YoY and CAGR measures
- `PowerBI_Model_and_Dashboard_Guide.txt` — relationship and report-page instructions
- `PhonePe_Pulse_Theme.json` — optional Power BI theme
- `PhonePe_Pulse_Business_Analyst_Project_Report.docx` — project report

## Dashboard pages planned
1. Executive Overview
2. Transaction Analysis
3. Geographical Analysis
4. User Analysis
5. Top Performers
6. Growth & Trends

## Important data notes
- The source amount field is not confirmed as PhonePe revenue or profit.
- Registered-user values are period snapshots, not unique lifetime users to be summed across all periods.
- The provided data does not contain age, gender, payment-method, cost, fee, or profit fields; these are not inferred.
- District geocoding may need validation in Power BI due to repeated district names across states.

## How to use
1. Download or clone this repository.
2. Open `index.html` to view the interactive dashboard preview (internet access is needed for its Plotly CDN library).
3. Open the CSVs in Power BI Desktop using **Get Data → Text/CSV**.
4. Follow `PowerBI_Model_and_Dashboard_Guide.txt` to create relationships.
5. Add measures from `DAX_Measures.txt` and build the report pages.

## Data source
PhonePe Pulse public data repository: https://github.com/PhonePe/pulse

## Disclaimer
This repository contains a prepared project package and an interactive HTML dashboard preview. It does not contain a native `.pbix` report file. The native Power BI report must be created and saved in Power BI Desktop.
