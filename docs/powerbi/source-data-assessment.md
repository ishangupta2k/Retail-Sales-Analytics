# Source Data Assessment

Inspection date: `2026-07-24`

The Power BI report uses the same sanitized CSV files as the SQL, AI assistant, and Tableau work in this repository.

## Sales Data

Source: `data/sales.csv`

| Profile Item | Value |
|---|---:|
| Rows | `19,098` |
| Distinct scan codes | `2,119` |
| Date range | `2026-05-18` to `2026-06-22` |
| Distinct sales dates | `35` |
| Blank department rows | `51` |
| Invalid dates | `0` |
| Total units sold | `47,516` |
| Total sanitized revenue | `146,819.68` |

Columns:

- `date`
- `scan_code`
- `description`
- `department`
- `units_sold`
- `revenue`

Sales grain:

One row represents item sales activity on a business date. The combination of `date + scan_code` is not unique, so report totals are calculated with measures.

Sales quality notes:

- `scan_code` is text because many values contain leading zeros.
- `996` scan codes have multiple sales descriptions.
- `85` scan codes have multiple sales departments.
- `60` rows have zero revenue.
- `9` rows have zero units sold.
- No negative sales units or revenue were found.

## Inventory Data

Source: `data/inventory.csv`

| Profile Item | Value |
|---|---:|
| Rows | `14,444` |
| Distinct scan codes | `14,444` |
| Snapshot date | `2026-06-23` |
| Invalid dates | `0` |
| Duplicate scan codes | `0` |
| Rows with `on_hand <= 0` | `12,883` |
| Rows with `on_hand <= 5` | `13,391` |
| Rows with non-negative `on_hand` from `0` through `5` | `12,016` |
| Rows with `ABS(over_short) >= 10` | `1,328` |

Columns:

- `date`
- `scan_code`
- `description`
- `beg_inv`
- `received`
- `sold`
- `on_hand`
- `over_short`

Inventory grain:

One row represents one item in the inventory snapshot dated `2026-06-23`.

Inventory quality notes:

- Negative `on_hand`, `beg_inv`, and `over_short` values are tracked as operational/data-quality exceptions.
- Negative inventory is excluded from the stockout-risk KPI.
- `inventory.sold` and `sales.units_sold` are treated as separate source-system fields because they differ for most shared scan codes.
- `received` is `0` for every row.

## Join Profile

Join key: `scan_code`

| Join Metric | Value |
|---|---:|
| Sales scan codes | `2,119` |
| Inventory scan codes | `14,444` |
| Common scan codes | `2,087` |
| Sold scan codes missing from inventory | `32` |
| Inventory scan codes not sold in sales window | `12,357` |
| Stockout-risk scan codes using the non-negative rule | `259` |

`scan_code` is the safest available join key. Descriptions vary for some scan codes, so item descriptions are not used as join keys.

## Supported Analysis

- Revenue by date, department, and item.
- Units sold by date, department, and item.
- Distinct sold items.
- Inventory item count.
- Low non-negative inventory count.
- Stockout risk count using low non-negative inventory plus matching sales activity.
- Overstock or slow-moving count using high inventory and no matching sales activity.
- Negative inventory count.
- Over/short exception count.
- Missing inventory count.
- Blank department count.

## Unsupported Analysis

The current data has no fields for:

- Profit or margin.
- Cost of goods.
- Customer, loyalty, basket, or receipt analysis.
- Vendor performance.
- Hourly sales.
- Promotion, staffing, holiday, weather, or causal analysis.
- Long-term seasonality.
- Full inventory movement over time.
- Automated order quantities.

## Public Repository Safety

The tracked schema has no customer names, employee names, addresses, credentials, tokens, or private store identifiers. The CSVs are documented as sanitized.
