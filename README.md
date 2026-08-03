# Retail Sales Analytics + AI Assistant

An end-to-end retail sales and inventory analytics project: SQL analysis, Python data loading, inventory metrics, and a grounded AI assistant over sanitized retail data.

## Live Tableau Dashboard

[![Retail Sales Performance dashboard — department revenue and daily sales trend](assets/screenshots/tableau-dashboard.png)](https://public.tableau.com/views/RetailSalesAnalytics_17825124731470/RetailSalesPerformanceDepartmentRevenueDailyTrend)

Interactive Tableau Public dashboard (revenue by department + daily sales trend):

**https://public.tableau.com/views/RetailSalesAnalytics_17825124731470/RetailSalesPerformanceDepartmentRevenueDailyTrend**

Built from `data/sales.csv`. `scan_code` is loaded as text so leading zeros are preserved; the uncategorized (blank) department — which Tableau labels `Null` — is excluded from the revenue ranking and flagged as a master-data gap.

## Power BI Report

Browser-built Power BI Service report: **Retail Operations Command Center - Power BI**.

The Power BI work uses the same sanitized CSV files and is scoped to sales performance, inventory risk, overstock or slow-moving items, and data-quality exceptions.

### Executive Summary

![Power BI Executive Summary](assets/screenshots/powerbi-executive-summary.png)

### Inventory Risk

![Power BI Inventory Risk](assets/screenshots/powerbi-inventory-risk.png)

### Validation

![Power BI Validation](assets/screenshots/powerbi-validation.png)

## Business Problem

A retail operator needs a lightweight way to review sales performance, inventory exceptions, stockout risk, and item master-data gaps from sanitized point-of-sale and inventory exports.

## Data Used

- `data/sales.csv`: daily item-level sales totals from `2026-05-18` to `2026-06-22`.
- `data/inventory.csv`: one inventory snapshot from `2026-06-23`.

The data is sanitized. Revenue is useful for relative analysis, not audited financial reporting.

## Methods

- Loaded both CSV files into SQLite with `scripts/load_sqlite.py`.
- Treated `scan_code` as text so leading zeros are preserved.
- Used SQL to calculate department revenue, top-selling items, daily trends, low inventory, stockout risk, overstock items, over/short exceptions, and sold items missing from inventory.
- Built a grounded assistant that routes natural-language questions to approved SQLite-backed tools and refuses unsupported questions.
- Added evaluation tests for grounded answers and refusal behavior.
- Documented source data, assumptions, AI assistant design, and limitations in `docs/`.
- Added browser-only Power BI report documentation under `docs/powerbi/`.

## Key Metrics

- Sales rows loaded: `19,098`
- Inventory rows loaded: `14,444`
- Distinct sales dates: `35`
- Low non-negative inventory items: `12,016`
- Negative inventory exception items: `1,375`
- Stockout-risk items excluding negative inventory: `259`
- Overstock / slow-moving items: `70`
- Sold scan codes missing from inventory: `32`

## Sample Findings

- Highest revenue departments: `BEER & WINE`, `LOTTERY`, and `GENERIC CIGARETTE`.
- Highest revenue day in the sales file: `2026-05-21`, with `7,400.72` sanitized revenue and `2,533` units sold.
- The stockout-risk rule surfaces items with matching sales activity and low non-negative `on_hand`; negative inventory is tracked separately as an exception.
- The missing-inventory query found sold scan codes absent from the inventory snapshot, which suggests item-master or inventory-file gaps.

## Limitations

- No customer, receipt, basket, or loyalty data.
- No cost, margin, or profit fields.
- Inventory is a single snapshot, not a full inventory history.
- Revenue is sanitized/scaled.
- Daily sales data cannot explain causes like promotions, staffing, holidays, or weather.

## How To Run

```bash
python3 scripts/load_sqlite.py
sqlite3 data/retail.db < sql/analysis_queries.sql
```

Ask the assistant:

```bash
python3 scripts/assistant.py "Which departments have the most revenue?"
python3 scripts/assistant.py "What items are stockout risks?"

# Refused on purpose: there is no cost/margin data, so the assistant
# declines instead of guessing.
python3 scripts/assistant.py "What products have the highest profit margin?"
```

Run evaluation tests:

```bash
python3 tests/evaluate_assistant.py
```

Useful docs:

- `docs/data_dictionary.md`
- `docs/ai_assistant.md`
- `reports/retail_summary.md`
- `docs/powerbi/requirements.md`
- `docs/powerbi/source-data-assessment.md`
- `docs/powerbi/data-model.md`
- `docs/powerbi/dax-measures.md`
- `docs/powerbi/validation.md`

## What's Included

- CSV-to-SQLite loader
- SQL analysis queries
- Data dictionary
- Dashboard-style summary report
- Published interactive Tableau Public dashboard
- Browser-built Power BI report screenshots and documentation
- Grounded AI assistant
- Evaluation tests
