# Power BI Validation

The Power BI measures were reconciled against CSV totals, the SQLite database created by `scripts/load_sqlite.py`, and SQL queries in `sql/analysis_queries.sql`.

## Baseline Checks

Source data:

| Check | Value |
|---|---:|
| Sales rows | `19,098` |
| Inventory rows | `14,444` |
| Sales date range | `2026-05-18` to `2026-06-22` |
| Inventory snapshot date | `2026-06-23` |

Sales totals:

| Metric | Power BI Result | Status |
|---|---:|---|
| Total Revenue | `146,819.68` | Pass |
| Total Units Sold | `47,516` | Pass |
| Sales Days | `35` | Pass |
| Distinct Sold Items | `2,119` | Pass |

Inventory and exception totals:

| Metric | Power BI Result | Status |
|---|---:|---|
| Inventory Items | `14,444` | Pass |
| Negative Inventory Items | `1,375` | Pass |
| Low Non-Negative Inventory Items | `12,016` | Pass |
| Stockout Risk Items | `259` | Pass |
| Overstock Slow Moving Items | `70` | Pass |
| Over Short Exceptions | `1,328` | Pass |
| Sold Items Missing Inventory | `32` | Pass |

## Report Checks

| Check | Result |
|---|---|
| Leading-zero scan codes retained | Pass |
| Blank departments displayed as `Uncategorized` | Pass |
| Negative inventory excluded from stockout risk | Pass |
| Inventory snapshot not presented as a historical inventory trend | Pass |
| Executive Summary line chart uses raw `sales[date]` | Pass |
| Power BI screenshots saved under `assets/screenshots/` | Pass |

## Difference Log

No Power BI versus SQL differences were found for the validated measures.
