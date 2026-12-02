# Retail Sales & Profit Analysis

Which parts of the retail business generate the most sales and profit? I analyzed 8,399 transaction rows across 21 fields in Excel, then built a Power BI dashboard to compare regions, product categories, and customer segments.

![Power BI dashboard comparing retail sales and profit by category, region, and year](Dashboard%20Overview.PNG)

## Findings

| Question | Result |
| --- | --- |
| Which category led on both sales and profit? | Technology generated 5.98 million in sales and 886,000 in profit. |
| Which customers generated the most sales? | The corporate segment accounted for 5.50 million of the 14.92 million total. |
| Which region led on sales? | The West recorded 3.60 million, followed by Ontario at 3.06 million. |

## How I counted orders

The cleaned data contains 8,399 transaction rows and **5,496 distinct order IDs**. A separate workbook sheet reports 8,398 orders. I used the distinct ID count so an order appearing on multiple rows counts once. I also standardized dates and checked the cleaned records for blanks and exact duplicates.

[Explore the Excel workbook](%F0%9F%93%8A%20Cleaned%20Project%20Retail%20Sales%20%26%20Profit%20Analysis.xlsx) · [Read the project summary](Retail_Sales_Profit_Analysis_Summary.docx)
