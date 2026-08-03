# Retail Sales Summary Report

This report is a dashboard-style summary built from `data/retail.db`.

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Sanitized revenue | `146,819.68` |
| Units sold | `47,516` |
| Sales days | `35` |
| Sold scan codes | `2,119` |
| Inventory items | `14,444` |
| Low non-negative inventory items | `12,016` |
| Negative inventory exception items | `1,375` |
| Stockout-risk items excluding negative inventory | `259` |
| Over/short exceptions `>= 10` units | `1,328` |
| Sold scan codes missing from inventory | `32` |

## Dashboard Sections

### Sales Performance

Purpose: show where revenue and units are coming from.

Views:

- Revenue by department
- Top-selling items
- Daily sales trend

### Inventory Risk

Purpose: highlight stock and count issues for operational review.

Views:

- Low non-negative inventory
- Negative inventory exceptions
- Stockout-risk items
- Inventory over/short exceptions

### Master Data Gaps

Purpose: highlight mismatched sales and inventory records.

Views:

- Items sold but missing from inventory
- Inventory items with no sales in the sales window

## Sample Insights

- `BEER & WINE` is the highest-revenue department in the current sales file.
- `2026-05-21` is the highest-revenue sales date in the current data.
- There are `32` sold scan codes missing from the inventory snapshot.
- Low non-negative inventory is widespread in the snapshot, while negative inventory is reviewed separately as an operational exception.

## Source Queries

The metrics and views come from:

- `sql/analysis_queries.sql`
- `scripts/load_sqlite.py`

Run:

```bash
python3 scripts/load_sqlite.py
sqlite3 data/retail.db < sql/analysis_queries.sql
```

## Tableau Public Dashboard

Live: **https://public.tableau.com/views/RetailSalesAnalytics_17825124731470/RetailSalesPerformanceDepartmentRevenueDailyTrend**

Built from `data/sales.csv`, with `scan_code` loaded as text so leading zeros are preserved. The current dashboard contains:

- Bar chart: revenue by department (sorted descending, uncategorized/blank department excluded — Tableau labels it `Null`)
- Line chart: daily sales trend

## Power BI Report Screenshots

The browser-built Power BI Service report uses the same sanitized CSV files and includes:

- `assets/screenshots/powerbi-executive-summary.png`
- `assets/screenshots/powerbi-inventory-risk.png`
- `assets/screenshots/powerbi-validation.png`
