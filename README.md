# Flipkart E-commerce Analytics

A star-schema data warehouse and Power BI report on 80,000 Flipkart product listings, plus an interactive web dashboard of the same analysis.

Built for Data Warehousing and Mining (E1CAA311), BCA Semester IV, Alliance University.

**Tools:** Power BI Desktop · Power Query · DAX · Star schema modelling · HTML / Chart.js dashboard

## Key findings

| Finding | Number |
|---|---|
| Total revenue (final price × units sold) | ₹4.76 lakh crore on 200.6M units |
| Premium listings (over ₹30k) | 33% of listings, 58% of revenue |
| Budget listings (under ₹10k) | 22% of listings, 5% of revenue |
| Discounts and volume | Average units per listing stay near 2,500 from 0% to 50% discount |
| Discounts and revenue | Revenue per listing at 41–50% discount is about half of the no-discount level |
| Ratings, delivery days, warranty, return window | No visible effect on units sold (correlation about 0.00) |

**About the data:** the Kaggle dataset is synthetic. Revenue is spread almost evenly across the 8 categories (12.3–12.7% each), 15 brands (6.5–6.8% each) and 8 seller cities (12.1–12.9% each). The dashboard reports this openly and focuses on pricing and discounts, where the data does show clear patterns.

## What's in this repo

| File | What it is |
|---|---|
| `Flipkart_Analytics_Dashboard.html` | Interactive dashboard (open in any browser, dark and light theme) |
| `Power BI.pbix` | The Power BI report, dark theme (open in Power BI Desktop) |
| `Flipkart_Dark_Theme.json` | Matching Power BI theme (View → Themes → Browse for themes) |
| `screenshots/` | Dashboard screenshots used in this README |
| `flipkard.csv` | Source data: 80,000 product listings, 25 columns |
| `DWM report.pdf` | Full project report |
| `DAX_fixes.md` | Corrected DAX measures and price-tier logic |

## How it was built

**1. Cleaning in Power Query**
Checked duplicates on `product_id`, handled missing values, fixed data types, filtered invalid prices and dates, split `listing_date` into year and month, and added a **Price Tier** column (Budget / Mid-Range / Premium).

**2. Data model (star schema)**
- `flipkard`: fact table (price, units sold, rating, seller city, listing date)
- `dim_category`: category dimension
- One-to-many relationship on `category_id`

**3. DAX measures**
Revenue is calculated as `SUMX(flipkard, flipkard[final_price] * flipkard[units_sold])`. See `DAX_fixes.md` for the full list.

## Dashboard preview

Screenshots of the interactive dashboard (`Flipkart_Analytics_Dashboard.html`).

### Overview
Revenue, units, products, rating and price KPIs, revenue over time and by category, plus three key insights.

![Overview](screenshots/01-overview.png)

### Trends
Revenue by listing year, units sold by month, and when products get listed.

![Trends](screenshots/02-trends.png)

### Categories and brands
Revenue by brand, units by category, and a category × brand revenue index (100 = expected).

![Categories and brands](screenshots/03-categories-brands.png)

### Cities and sellers
Bubble map of seller cities, with revenue by city and by seller.

![Cities and sellers](screenshots/04-cities-sellers.png)

### Pricing and discounts
Premium listings earn most of the revenue, discounts don't lift volume, and rating, delivery days and return window don't move sales.

![Pricing and discounts](screenshots/05-pricing-discounts.png)

### Products
Searchable, sortable table of the top 400 products by revenue.

![Products](screenshots/06-products.png)

## Dashboard pages

1. **Overview**: KPIs, revenue by listing month, revenue by category, key insights
2. **Trends**: revenue by year, units by month, listing seasonality
3. **Categories and brands**: revenue by brand, units by category, category × brand revenue index
4. **Cities and sellers**: bubble map of seller cities, revenue by city and by seller
5. **Pricing and discounts**: price-tier mix, discount impact on units and revenue, what does not drive sales
6. **Products**: searchable, sortable table of the top 400 products

## Business questions it answers

- Which price tiers earn the most revenue?
- Do discounts increase units sold, and what do they cost in revenue?
- Which factors (rating, delivery time, warranty, returns) relate to sales?
- How evenly is revenue spread across categories, brands and cities?

---
**Author:** Piyush Tandale · [Portfolio](https://piyush-tandale-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/piyushtandale/)
