# Sales Data Analysis (Power BI + Python)

Contents:
- `sales_data.csv` : sample retail sales data
- `sales_analysis.ipynb` : Python notebook (Pandas) showing cleaning, analysis, and visualizations
- `powerbi_instructions.md` : steps to build a Power BI report using the CSV

Power BI instructions (quick):
1. Open Power BI Desktop.
2. Get Data -> Text/CSV -> select `sales_data.csv`.
3. In Power Query, change types if needed and click 'Close & Apply'.
4. Create measures: Total Sales = SUM(units_sold * unit_price) (or create column 'sales' = units_sold * unit_price in Power Query).
5. Build visuals: Bar chart for sales by product, map/filled map by region, line chart for sales over time.
6. Save your report as `Sales_Report.pbix` locally.

Notes: I could not generate a `.pbix` file here, so follow the instructions to create the Power BI report locally using the provided CSV.
