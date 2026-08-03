# Power Query Transformations

The browser-built Power BI report applies minimal transformations to preserve the sanitized source data while making report fields usable.

## Applied Types

Sales:

| Column | Type |
|---|---|
| `date` | Date |
| `scan_code` | Text |
| `description` | Text |
| `department` | Text |
| `units_sold` | Whole number |
| `revenue` | Decimal number |

Inventory:

| Column | Type |
|---|---|
| `date` | Date |
| `scan_code` | Text |
| `description` | Text |
| `beg_inv` | Whole number |
| `received` | Whole number |
| `sold` | Whole number |
| `on_hand` | Whole number |
| `over_short` | Whole number |

## Department Cleanup

Blank department values in `sales` are reported as `Uncategorized`.

```powerquery
Table.ReplaceValue(#"Changed column type", "", "Uncategorized", Replacer.ReplaceValue, {"department"})
```

## Business Rules Preserved

- Negative inventory remains in the model as an operational exception.
- Low non-negative inventory is defined as `on_hand` from `0` through `5`.
- Overstock or slow-moving items use `on_hand >= 25` with no matching sales activity in the sales window.
- Source rows are retained for validation against SQL and CSV baselines.
