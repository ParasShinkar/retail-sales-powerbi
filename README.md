# Retail Sales and Promotion Analytics (Power BI)

A Power BI report on store sales, built on a star-schema-style Excel workbook: one sales table plus customer, product and promotion dimension tables. It looks at sales trends, top and bottom products, city-level sales, and the effect of promotions.

> **Course context:** <!-- Edit: say whether this was built following a course or brief, and what you did yourself. -->

## Business question
Which products, product lines and cities drive sales, and how do promotions and discounts affect net sales and profit?

## Data (`data/store_data.xlsx`)
| Sheet | Rows | Contents |
|---|---|---|
| `Sheet3` (sales) | 3,510 | Date, CustomerID, PromotionID, Product ID, Units Sold, plus price, discount and net-sales columns |
| `Dim Customers` | 50 | Customer ID, name, city, state, pincode, contact details |
| `Dim Product` | 30 | Product ID, name, product line (8 lines), price in INR |
| `Dim Promotion` | 5 | Promotion name, ad type, coupon code, price-reduction type |

- **Period:** 1 Jan 2020 to 1 Jan 2024. Data for 2024 is a single day.
- **Sales table inputs:** only date, customer, promotion, product and units sold are filled in. The price, total sales, discount and net sales columns are empty in the workbook and are calculated in Power BI.
- **Promotions:** 79.5% of sales rows (2,790) have no promotion (`PromotionID = 0`). Of the promoted rows, PR001 Summer Sale (20% off) is the most common, with 574 rows.
- **Integrity:** every product ID and customer ID in the sales table exists in its dimension table. Two rows appear twice (3,508 unique rows).

## Report pages
| Page | Visuals |
|---|---|
| Overview | Discount by promotion, Profit vs Net Sales scatter, Sales Trends over time, a city map of net sales, order count card |
| Top/Bottom 5 Analysis | Top 5 and Bottom 5 products by net sales, profit and units sold |
| Requirement 4 / Req 4 | Total profit, total quantity and total sales column and bar charts with a date slicer |
| Page 1 | Detail table of sales with slicers for promotion, customer, date and product |
| Page 2 | Slicers for customer and promotion |

## Calculated fields in Power BI
Price Per Unit, Total Sales, Discount Percentage, Discount Value, Net Sales, Profit and Order ID are created in the data model. <!-- Edit: describe how Profit is calculated. The workbook contains no cost column, so state the assumption you used (for example a fixed margin %). -->

## Figures computed from the workbook
These use units sold multiplied by list price (gross sales, before promotions), after removing the two duplicate rows. They are not the dashboard's net-sales figures.

| Metric | Value |
|---|---|
| Unique sales rows | 3,508 |
| Units sold | 7,121 |
| Gross sales (units x list price) | INR 129,445,379 (about 12.9 crore) |
| Gross sales by year | 2020: 33.2m, 2021: 31.2m, 2022: 29.7m, 2023: 35.3m |

| Product line | Gross sales (INR) |
|---|---|
| Electronics | 95,381,298 |
| Home Appliances | 12,194,914 |
| Clothing | 6,763,560 |
| Footwear | 4,991,249 |
| Accessories | 4,846,506 |
| Bags | 3,893,024 |
| Kitchenware | 1,005,868 |
| Personal Care | 368,960 |

- Electronics is 73.7% of gross sales. The top products by gross sales are Apple iPhone 14, Apple MacBook Air and Sony Bravia 55" TV.
- By units, Apple iPhone 14 (281), Raymond Suit (271) and Zara Casual Shirt (269) lead, so unit volume and sales value rank products differently.
- By city, Bhopal, Kanpur and Indore have the highest gross sales.

## Limitations
- Net sales and profit depend on discount and profit rules that live in the Power BI model. Check them against the dashboard before quoting any net or profit figure.
- 2024 holds one day of data, so it should not be used in year comparisons.
- Customer, product and promotion data look like a sample or fictional dataset.
- City names in the customer table contain trailing spaces, so trim them (Power Query: Transform > Format > Trim) before grouping or mapping.

## Repository structure
```
data/        store_data.xlsx
power-bi/    Power BI report (.pbix)
```

## Author
Paras Shinkar
