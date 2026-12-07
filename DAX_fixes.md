# DAX fixes for Power BI.pbix

The original `Total Revenue` added up prices and ignored how many units were sold. Replace the measures below in Power BI Desktop (Modeling → select measure → edit formula bar).

## 1. Total Revenue (main fix)
```dax
Total Revenue = SUMX ( flipkard, flipkard[final_price] * flipkard[units_sold] )
```
Result: about ₹4.76 lakh crore (was ₹189.6 crore with `SUM(final_price)`).

## 2. Revenue by Category
The old version filtered with `MAX(category_id)`, which breaks on totals. The model relationship already filters by category, so a plain measure works:
```dax
Revenue by Category = [Total Revenue]
```
Use it on a visual with `dim_category[Category]` on the axis.

## 3. Revenue All Categories (for % share)
```dax
Revenue All Categories = CALCULATE ( [Total Revenue], ALL ( dim_category ) )
Revenue Share % = DIVIDE ( [Total Revenue], [Revenue All Categories] )
```

## 4. Average discount (new)
```dax
Avg Discount % = AVERAGE ( flipkard[discount_percent] ) / 100
```

## 5. Revenue per listing (new, shows discount impact)
```dax
Revenue per Listing = DIVIDE ( [Total Revenue], COUNTROWS ( flipkard ) )
```

## 6. Price Tier (Power Query conditional column)
The old thresholds (under 500, 500–2000, over 2000) put 96% of products in Premium because prices run from ₹200 to ₹60,000. Use:

| Tier | Rule | Share of listings |
|---|---|---|
| Budget | final_price < 10,000 | 22% |
| Mid-Range | 10,000 ≤ final_price < 30,000 | 45% |
| Premium | final_price ≥ 30,000 | 33% |

Power Query M:
```m
= Table.AddColumn(Source, "Price Tier", each
    if [final_price] < 10000 then "Budget"
    else if [final_price] < 30000 then "Mid-Range"
    else "Premium")
```

## 7. Premium Products flag
```dax
Premium Products = IF ( MAX ( flipkard[final_price] ) >= 30000, "Premium", "Standard" )
```
