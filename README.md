# DAX Practice — Create New Columns

A Power BI practice project focused on writing DAX calculated columns
against a `Sales_Data` table, covering arithmetic, conditional logic, date
functions, and text formatting.

## Files

| File | Description |
|---|---|
| `DAX.pbix` | Power BI report file — open in Power BI Desktop to see the `Sales_Data` table with all calculated columns applied. |
| `NEW_COLUMN__1_.pdf` | Assignment brief listing each calculated column, its DAX formula, and what it does. |

## Table

All formulas below apply to the `Sales_Data` table, which is expected to
contain at least: `Quantity`, `Unit Price`, `Cost Price`, `Discount`,
`Date`, and `Category`.

## Calculated columns

| # | Column | Formula | Purpose |
|---|---|---|---|
| 1 | Total Sales | `Quantity * Unit Price` | Total before discount |
| 2 | Discount Amount | `Total Sales * Discount` | Discount value in ₹ |
| 3 | Net Sales | `Total Sales - Discount Amount` | Sales after discount |
| 4 | Profit | `Net Sales - (Quantity * Cost Price)` | Net Sales − Total Cost |
| 5 | Profit % | `DIVIDE(Profit, Net Sales, 0)` | Margin as a percentage |
| 6 | Sales Category | `IF(Net Sales > 30000, "High", IF(Net Sales >= 10000, "Medium", "Low"))` | Buckets orders by sales amount |
| 7 | Month Name | `FORMAT(Date, "MMMM")` | Month name from date |
| 8 | Year | `YEAR(Date)` | Year from date |
| 9 | Is Electronic | `IF(Category = "Electronics", "Yes", "No")` | Quick filter for Electronics |
| 10 | Quantity Status | `IF(Quantity >= 5, "Bulk Order", "Regular Order")` | Order size category |
| 11 | Order Age (Days) | `DATEDIFF(Date, TODAY(), DAY)` | Days since the order was placed |
| 12 | Cost Category | `IF(Cost Price > 20000, "Expensive", IF(Cost Price >= 5000, "Moderate", "Cheap"))` | Buckets by cost price |
| 13 | Year-Month | `FORMAT(Date, "YYYY-MM")` | Sortable year-month key for visuals |
| 14 | Day Name | `FORMAT(Date, "dddd")` | Day of week from date |
| 15 | Discount Label | `IF(Discount > 0, "Discounted", "Full Price")` | Flags discounted orders |
| 16 | Days Since Order | `TODAY() - Date` | Simpler alternative to Order Age |

## How to use

1. Open `DAX.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) to view the finished model, **or**
2. Start from your own `Sales_Data` table and add each column above in order (later columns depend on earlier ones, e.g. Discount Amount needs Total Sales, Profit needs Net Sales).
3. Refer to `NEW_COLUMN__1_.pdf` for the original task list and explanations.

## Requirements

- Power BI Desktop (Windows)
