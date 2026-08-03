# Power BI Semantic Model

The Power BI report uses a lean two-table semantic model built from the sanitized CSV exports in `data/`.

## Tables

| Table | Source | Grain |
|---|---|---|
| `sales` | `data/sales.csv` | Item sales activity by business date. `date + scan_code` is not unique, so report totals use measures. |
| `inventory` | `data/inventory.csv` | One inventory snapshot row per scan code for `2026-06-23`. |

## Relationship

| From | To | Cardinality | Cross-filter direction | Status |
|---|---|---|---|---|
| `inventory[scan_code]` | `sales[scan_code]` | One-to-many | Single | Active |

Power BI may display the same relationship from the sales side as `sales` many-to-one `inventory`.

## Modeling Notes

- `scan_code` is stored as text in both tables to preserve leading zeros.
- The first report version does not add separate Product or Date tables; the two source tables support the validated sales, inventory, risk, and exception metrics.
- Inventory visuals use `inventory[description]`.
- Sales visuals use `sales[description]` and `sales[department]`.
- Blank sales departments are labeled as `Uncategorized`.
