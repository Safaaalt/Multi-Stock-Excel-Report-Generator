# Multi-Stock Excel Report Generator
Standalone Jupyter notebook (`multi_stock_excel_report.ipynb`) automating the download of 6 
months of daily market data for `AAPL`, `MSFT`, `NVDA`, and `GOOG` into a multi-tab Excel 
workbook (`Multi_Stock_Report.xlsx`).
## What It Does- Loops through `["AAPL", "MSFT", "NVDA", "GOOG"]` using `yfinance` with 
`multi_level_index=False`.- Strips timezone metadata from each datetime index (`tz_localize(None)`) so Excel accepts the 
timestamps.- Writes each stock into its own named worksheet tab via `pd.ExcelWriter(..., 
engine="openpyxl")`.- Verifies the generated sheet names and previews the `AAPL` tab with `pd.ExcelFile`.
## Setup & Usage
```bash
pip install pandas yfinance openpyxl jupyter
jupyter notebook multi_stock_excel_report.ipynb
