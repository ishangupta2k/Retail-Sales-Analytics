# Power BI Report Scope

The **Retail Operations Command Center - Power BI** report helps a retail operator review sales performance, inventory risk, overstock or slow-moving products, and data-quality exceptions from sanitized sales and inventory exports.

## Audience

| User | Report Need |
|---|---|
| Store owner | Fast view of sales performance and operational risk. |
| Operations manager | Prioritized exceptions and follow-up work. |
| Inventory manager | Low stock, overstock, and inventory-control review. |
| Business analyst | Documented metrics, assumptions, validation, and limitations. |

## Supported Decisions

- Departments and items driving sales.
- Revenue and units trends across the available sales dates.
- Recently selling items with low non-negative inventory.
- Overstock or slow-moving items with high inventory and no matching sales activity.
- Data-quality and inventory-control issues that affect operational trust.

## Report Pages

| Page | Purpose |
|---|---|
| `Validation` | Reconcile Power BI measures against SQL and CSV baselines. |
| `Executive Summary` | Present top-level sales and inventory-risk KPIs with revenue visuals. |
| `Inventory Risk` | Review low inventory, negative inventory, over/short exceptions, and item-level inventory records. |

## Validated KPIs

| Metric | Value |
|---|---:|
| Total Revenue | `146,819.68` |
| Total Units Sold | `47,516` |
| Sales Days | `35` |
| Distinct Sold Items | `2,119` |
| Inventory Items | `14,444` |
| Low Non-Negative Inventory Items | `12,016` |
| Stockout Risk Items | `259` |
| Overstock or Slow-Moving Items | `70` |
| Sold Items Missing Inventory | `32` |
| Negative Inventory Items | `1,375` |
| Over/Short Exceptions | `1,328` |

## Scope Boundaries

- Built in Power BI Service through the browser.
- Sanitized public CSV inputs only.
- `scan_code` preserved as text.
- Scope excludes Power BI Desktop, PBIX files, local gateways, SSRS, Visual Studio, and SQL Server Management Studio.
- Scope excludes profit, margin, customer, vendor, promotion, staffing, weather, and causal analysis because those fields are not present.
