# Superstore Sales Analysis (Excel)

An end-to-end analysis of Superstore sales data in Excel: data cleaning, pivot tables, charts and business insights.

## Dataset
- About 5,900 order rows with 21 columns (order and ship dates, customer, region, category, sales, quantity, profit, returns, payment mode)
- Source: Kaggle "Superstore Sales Dataset"

## Tools
Microsoft Excel (Pivot Tables, PivotCharts, formulas, Remove Duplicates, Find & Replace)

## What I did
1. *Data cleaning*
   - Fixed mixed date formats: some dates were text (dd-mm-yyyy) and some were read with day and month swapped. Rebuilt Order Date and Ship Date with a formula.
   - Replaced #N/A in the Returns column with "Not Returned".
   - Checked for duplicate rows (none found) and blank cells.
2. *Analysis*
   - Built pivot tables for Profit and Sales by Category.
   - Added a Profit Margin column.
   - Drilled into Furniture by Sub-Category.
3. *Dashboard*
   - Sales vs Profit by Category chart with key insights.

## Key insights
- *Technology* gives the most profit (about 90,458, around 52% of total profit) with a margin of about 19%.
- *Office Supplies* has the highest sales (about 643,708) and a margin of about 12%.
- *Furniture* sales (about 451,509) are close to Technology (about 470,588), but its profit margin is only about 2%.
- *Tables* lose about 11,092 in profit, which pulls Furniture down. Chairs (13,407) and Furnishings (8,034) are profitable.

## Monthly sales trend
- Grouped orders by month and year and compared 2019 vs 2020 with a line chart
- Total sales grew about 77% from 2019 (564,680) to 2020 (1,001,125)
- September to December brings about 50% of all sales; December 2020 is the biggest month (166,185)
- October dips below September and November in both years

## Files
- SuperStore Project.xlsx: cleaned data, pivot tables and the Dashboard sheet

## Next steps
- Repeat the analysis in SQL
