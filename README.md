# Flipkart E-commerce Analytics — Power BI Data Warehouse

A star-schema data warehouse and five-page interactive Power BI report built on an 80,000-row Flipkart products dataset (Kaggle). Built for the Data Warehousing and Mining course (E1CAA311), BCA Semester IV, Alliance University.

**Tools:** Power BI Desktop · Power Query · DAX · Star schema modelling

## What's in this repo

| File | What it is |
|---|---|
| `Power BI.pbix` | The Power BI report (open in Power BI Desktop) |
| `flipkard.csv` | Source data: 80,000 product listings, 25 columns |
| `DWM report.pdf` | Full project report: cleaning steps, model, DAX and every report page |

## How it was built

**1. Cleaning in Power Query (10 steps)**
Removed duplicates on `product_id`, handled missing prices and units, fixed data types, filtered invalid prices and future dates, split `listing_date` into year and month, and added a **Price Tier** column (Budget / Mid-Range / Premium).

**2. Data model (star schema)**
- `flipkard` — fact table (price, units sold, rating, seller city, listing date)
- `dim_category` — category dimension
- One-to-many relationship on `category_id`

**3. DAX measures (10)**
Total Revenue, Total Units Sold, Total Products, Avg Rating, Unique Brands, Max/Min Price, Revenue by Category, Revenue All Categories (with `ALL()` for % share), and a Premium/Standard segment flag.

## Report pages

1. **Overview** — KPI cards (revenue, products, rating, brands) and units sold by category
2. **Trend Analysis** — units and revenue over time, with Year → Quarter → Month → Day drill-down
3. **Category Analysis** — revenue by category, brand treemap, category × brand matrix
4. **Geographical Report** — seller-city revenue map and top cities by revenue and volume
5. **Detailed Report** — product-level table with category and brand slicers

Interactivity: slicers, cross-filtering, date drill-down, drill-through to the detail page, and custom tooltips.

## Business questions it answers

- Which categories and brands drive the most revenue and volume?
- How do sales change over time?
- Which seller cities contribute the most revenue?
- How are products spread across Budget, Mid-Range and Premium price tiers?

---
**Author:** Piyush Tandale · [Portfolio](https://piyush-tandale-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/piyushtandale/)
