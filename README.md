# Retail Sales & Profit Analysis

**Business analytics portfolio · Excel · Power BI · DAX**

## Project overview

Which categories, markets and customer segments drive retail revenue and profit? This analysis examines **8,399 transaction rows across 21 fields** and uses a Power BI dashboard to compare business performance by category, region, segment and year.

| Key metric | Result |
| --- | ---: |
| Transaction rows | 8,399 |
| Distinct order IDs | 5,496 |
| Total sales | 14.92 million |
| Leading category | Technology |

## Dashboard

![Retail sales and profit Power BI dashboard](Dashboard%20Overview.PNG)

## Key findings

- **Technology** led revenue and profit: 5.98 million in sales and approximately 886,000 in profit.
- **Corporate customers** contributed 5.50 million in sales.
- **West** led regional sales at 3.60 million, followed by Ontario at 3.06 million.

## Approach and data quality

1. Standardized dates and checked the cleaned data for blanks and exact duplicates using Excel.
2. Distinguished transaction rows from unique orders to avoid double-counting.
3. Used Power BI and DAX to summarize sales and profit by business dimension.

The cleaned records have **5,496 distinct order IDs**. A separate workbook sheet reports 8,398 orders; the distinct-ID count is used here because orders can contain multiple transaction rows. Monetary values are presented in the dataset's units.

## Project files

| File | Purpose |
| --- | --- |
| [Cleaned Excel workbook](%F0%9F%93%8A%20Cleaned%20Project%20Retail%20Sales%20%26%20Profit%20Analysis.xlsx) | Source records and workbook analysis |
| [Dashboard preview](Dashboard%20Overview.PNG) | Power BI report screenshot |
| [Project summary](Retail_Sales_Profit_Analysis_Summary.docx) | Original project documentation |
