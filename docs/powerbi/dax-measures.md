# DAX Measures

Status: validated against the SQL/CSV baseline.

These are the Power BI measures used in the browser-built report.

## Sales Measures

```DAX
Total Revenue = SUM(sales[revenue])
```

```DAX
Total Units Sold = SUM(sales[units_sold])
```

```DAX
Sales Days = DISTINCTCOUNT(sales[date])
```

```DAX
Distinct Sold Items = DISTINCTCOUNT(sales[scan_code])
```

## Inventory Measures

```DAX
Inventory Items = DISTINCTCOUNT(inventory[scan_code])
```

```DAX
Negative Inventory Items =
CALCULATE(
    DISTINCTCOUNT(inventory[scan_code]),
    inventory[on_hand] < 0
)
```

```DAX
Low Non-Negative Inventory Items =
CALCULATE(
    DISTINCTCOUNT(inventory[scan_code]),
    inventory[on_hand] >= 0,
    inventory[on_hand] <= 5
)
```

```DAX
Over Short Exceptions =
CALCULATE(
    DISTINCTCOUNT(inventory[scan_code]),
    ABS(inventory[over_short]) >= 10
)
```

## Risk Measures

These measures assume the active single-direction relationship from `inventory[scan_code]` to `sales[scan_code]`.

```DAX
Stockout Risk Items =
COUNTROWS(
    FILTER(
        inventory,
        inventory[on_hand] >= 0
            && inventory[on_hand] <= 5
            && CALCULATE(SUM(sales[units_sold])) > 0
    )
)
```

```DAX
Overstock Slow Moving Items =
COUNTROWS(
    FILTER(
        inventory,
        inventory[on_hand] >= 25
            && CALCULATE(COUNTROWS(sales)) = 0
    )
)
```

```DAX
Sold Items Missing Inventory =
COUNTROWS(
    EXCEPT(
        VALUES(sales[scan_code]),
        VALUES(inventory[scan_code])
    )
)
```

All measures listed here were validated against the SQL baseline before screenshots were added to the repository.

## Validated Baseline Values

- Total Revenue: `146,819.68`
- Total Units Sold: `47,516`
- Sales Days: `35`
- Distinct Sold Items: `2,119`
- Inventory Items: `14,444`
- Sold scan codes missing from inventory: `32`
- Overstock or slow-moving items: `70`
- Stockout risk items using non-negative inventory rule: `259`
- Negative inventory rows/items: `1,375`
- Over/short exceptions: `1,328`

The validated stockout-risk rule excludes negative inventory and uses the non-negative baseline of `259`.
