# E-Commerce Sales Analytics Dashboard (Power BI)

A 6-page interactive Power BI dashboard on 250,000 e-commerce orders, covering revenue, products, customers, delivery performance and discounts. The dataset is synthetic, provided during Power BI training.

**Tools:** Power BI Desktop, Power Query, DAX

![Sales Overview](images/1-sales-overview.png)

## Headline numbers

| Revenue | Orders | Units sold | Customers | Avg. revenue per order | Avg. delivery time |
|---|---|---|---|---|---|
| ₹5.93 bn | 250K | 312,395 | 40,000 | ₹23.7K | 4.5 days |

## Dashboard pages

| Page | Focus |
|---|---|
| Sales Overview | Revenue by state, month, year and payment mode; order status |
| Product & Category Dive | Category revenue, units, discounts, shipping cost, order value segments |
| Customer Dive | Customers by state, age group and tier; spend per customer |
| Delivery & Fulfillment | On-time delivery, cancellations, returns, order timing by hour and day |
| Discount, Pricing & Rating | Coupon impact, price bands, brand performance, ratings |
| Revenue Exploration | Decomposition tree to drill into revenue |

### Product & Category Dive
![Product and Category Dive](images/2-product-category.png)

### Customer Dive
![Customer Dive](images/3-customer.png)

### Delivery & Fulfillment
![Delivery and Fulfillment](images/4-delivery-fulfillment.png)

### Discount, Pricing & Rating
![Discount, Pricing and Rating](images/5-discount-pricing-rating.png)

### Revenue Exploration
![Revenue Exploration](images/6-revenue-exploration.png)

## Data model

Three CSV files (sales, products, customers) plus a date table and a measures table, in a star schema with `sales` as the fact table. All relationships are one-to-many with single-direction filtering.

![Data model](images/data-model.png)

## Data preparation

- Replaced blank coupon codes with `No Coupon`.
- Converted order and delivery dates from text to date type.
- Built a date table with `CALENDAR()` and marked it as the date table.
- Created calculated columns: delivery days, delivery segment, order value segment, order hour, price band and age group sort order.
- Kept all measures in a dedicated `My Measures` table.

## Sample DAX

```dax
On-Time Delivery % =
DIVIDE(
    CALCULATE([Total Orders], sales[Delivery Days] <= 3),
    [Total Orders]
)

Delivery Segment =
SWITCH(
    TRUE(),
    sales[Delivery Days] > 6, "Very Late (6+)",
    sales[Delivery Days] > 3, "Late (4-5)",
    sales[Delivery Days] > 1, "Standard (2-3)",
    "Next Day (1)"
)
```

## Key findings

- Electronics generates ₹4.31 bn, about 72.6% of revenue.
- UPI is the largest payment mode (53.6% of payment-mode revenue).
- Customers aged 18–45 contribute 92.9% of revenue.
- Only 33.4% of orders arrive within 3 days, and about 124.7K orders fall in the 6+ day segment.
- Cancellation and return rates are each about 5%.
- 20.1% of orders use a coupon, accounting for ₹1.16 bn of revenue against ₹4.77 bn without one.

## How to open

1. Install Power BI Desktop.
2. Open `E-Commerce_Sales_Analytics.pbix`.

## Limitations

- The data is synthetic, so rates such as cancellations, returns and on-time delivery are nearly uniform.
- The analysis is descriptive and does not show cause and effect.

## Author

**Soham Bhagwat** · [GitHub](https://github.com/iam-soham)

Completed during Power BI training at Seven Mentor Institute, Pune, under Aniruddha Jadhav Sir.
