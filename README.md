# Semi Sales Analysis (Power BI)

A one-page Power BI dashboard that analyses semi-annual (Jan-Jun) product sales, cost and profit.

**File:** `Semi_sales_analysis.pbix`  |  **Page:** Analysis Company (1280 x 720)  |  **Open with:** Power BI Desktop (free)

## What it shows

| Visual | Type | Fields |
|---|---|---|
| Total Sales, Total Cost, Total Profit, Profit Margin | Cards | `Sales[Total Sales]`, `Sales[Total Cost]`, `Sales[Total Profit]`, `Sales[Profit Margin]` |
| Total Profit by Size | Column chart | `Sales[Size]` x `Total Profit` |
| Total Sales by Month | Line chart | `Monthly_Sales[Month]` x Sum of `Monthly_Sales[Monthly Sales]` |
| Top 5 Products by Total Profit | Bar chart (Top N = 5) | `Sales[Product]` x `Total Profit` |
| Bottom 5 Products by Total Profit | Bar chart (Bottom N = 5) | `Sales[Product]` x `Total Profit` |
| Profit share by Color | Pie chart | `Sales[Color Code]` x `Total Profit` |

## Data

- Source: the Excel workbook, first sheet **Sales Semi Annual** (columns: ProductID, Product, Product Number, Cost, year, jan-jun), plus the lookup tables for categories and colors.
- Tables in the report: `Sales` (measures live here) and `Monthly_Sales` (months, used by the line chart).

## Cleaning steps (Power Query)

1. Short query names, correct data types, Trim / Clean on text columns.
2. Check Column quality and Column profile for errors, blanks and outliers.
3. Split `Product Number` (for example `VE-C304-S-BL`) into Category, Model, Size and Color Code.
4. Remove duplicates on ProductID and year, replace wrong values, remove extra columns.

## Measures

```
Total Profit  = Total Sales - Total Cost
Profit Margin = Total Profit / Total Sales
```

Total Sales and Total Cost are sums over the cleaned data. If Cost is stored once per product row, make sure it is not counted once per month after the months are unpivoted.

## How to use

1. Open the `.pbix` in Power BI Desktop.
2. If asked, point the data source to your copy of the Excel workbook (Home > Transform data > Data source settings).
3. Click **Refresh**.

## Known points to check

- The Cost, Profit and Margin cards are titled "Total Sales" and should be renamed.
- The Size column chart and the Color pie chart have no title.
- There is no Year slicer (2019 / 2020), so all years are shown together.
- Check that Profit Margin looks realistic (a value near 96% usually means Cost is under-counted).
