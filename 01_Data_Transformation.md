# Data Transformation & Modeling

## Data Preparation & Cleaning (Power Query)
While Excel and SQL were considered early on, Power Query inside Power BI Desktop was used for the entire ETL pipeline:
- **Data Types:** Validated and converted listing dates, financial revenues, and property count columns.
- **Null & Missing Values:** Standardized blank records in location and property type fields.
- **Calculated Columns & DAX Measures:** Formatted revenue displays in Billions (Nbn) and Millions (Nmn) for clean UI presentation.

## Core DAX Measures Used
- **Total Portfolio Value:** Sum of list prices across all active and sold properties.
- **Average Sales Velocity (Days):** Mean count of Days on Market (DOM) before listing completion.
- **Price Variance %:** Evaluation of actual selling prices versus original listing prices to measure discount rates.

---

[← Back to Main README](README.md) | [Next: Key Insights →](02_Key_Insights.md)
