# Retail Sales Analysis

A SQL project that uses MySQL to explore retail transaction data, clean it, and answer ten practical business questions about sales, customers and timing.

## Overview

The project looks at sales performance by product category, customer purchasing patterns, monthly revenue trends and transaction timing. SQL is used to inspect the dataset, fix selected data-quality issues, summarize records and produce results that support business decisions.

**Objectives**

- Inspect the structure and completeness of the retail sales dataset
- Standardize gender values and remove records with missing information
- Measure sales and transaction activity by product category and customer group
- Identify high-value transactions, top-spending customers and best-selling months
- Summarize transaction activity by time-of-day shift

## Dataset

The `retail_sales` table stores one row per transaction.

| Column | Description |
|---|---|
| `transaction_id` | Unique ID for each transaction (primary key) |
| `sale_date` | Date of the transaction |
| `sale_time` | Time of the transaction |
| `customer_id` | ID of the customer |
| `gender` | Customer gender (`M`/`F` values standardized to `Male`/`Female`) |
| `age` | Customer age |
| `category` | Product category: Clothing, Beauty or Electronics |
| `price_per_unit` | Price of one unit |
| `quantity` | Units sold in the transaction |
| `cogs` | Cost of goods sold |
| `total_sale` | Total sale amount |

## Tools & Technologies

- **MySQL** for table creation, data cleaning and analysis
- **SQL concepts:** filtering, aggregation (`SUM`, `COUNT`, `AVG`), `GROUP BY`, `CASE`, CTEs and window functions (`RANK`)

## Project Steps

1. **Create the table:** define `retail_sales` with a primary key and suitable data types.
2. **Inspect the data:** view the records to check structure and completeness.
3. **Clean the data:**
   - Find rows with `NULL` values in any column
   - Delete rows with missing values
   - Standardize gender values (`M` to `Male`, `F` to `Female`)
   - Verify the cleaned data
4. **Answer ten business questions** with SQL (listed below).
5. **Validate the results:** check total records, overall sales and duplicate transaction IDs.

## Business Questions & Results

| # | Question | Result |
|---|---|---|
| 1 | All sales on 5 Nov 2022 | 11 transactions |
| 2 | Clothing transactions with quantity above 2 in Nov 2022 | 29 transactions |
| 3 | Total sales and order count by category | Electronics: 313,810 (684 orders), Clothing: 311,070 (701), Beauty: 286,840 (612) |
| 4 | Average age of Beauty customers | 40.39 years |
| 5 | Transactions with total sale of 1,000 or more | 404 transactions |
| 6 | Transactions by gender and category | Female: Beauty 316, Clothing 348, Electronics 354. Male: Beauty 296, Clothing 353, Electronics 330 |
| 7 | Best-selling month in each year | December in both years: 72,880 (2022) and 69,145 (2023) |
| 8 | Top 5 customers by total sales | Customer 3 (38,440), 1 (30,750), 5 (30,405), 2 (25,295), 4 (23,580) |
| 9 | Unique customers per category | Clothing: 149, Electronics: 144, Beauty: 141 |
| 10 | Transactions by shift | Evening: 1,062, Morning: 558, Afternoon: 377 |

Shift definitions: Morning is before 12:00, Afternoon is 12:00 to before 18:00, and Evening is 18:00 onward.

### Sample query

```sql
-- Best-selling month in each year
WITH monthly_sales AS (
    SELECT
        EXTRACT(YEAR FROM sale_date)  AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        SUM(total_sale)               AS total_sales,
        RANK() OVER (
            PARTITION BY EXTRACT(YEAR FROM sale_date)
            ORDER BY SUM(total_sale) DESC
        ) AS rnk
    FROM retail_sales
    GROUP BY 1, 2
)
SELECT * FROM monthly_sales WHERE rnk = 1;
```

## Key Findings

- **Categories:** Electronics had the highest total sales, slightly ahead of Clothing and Beauty.
- **Customers:** Customer 3 spent the most, followed by customers 1 and 5. These customers could be targeted for retention.
- **Seasonality:** December was the top month in both years, which suggests a year-end sales pattern.
- **Timing:** The evening shift had the most transactions.
- **Reach:** Clothing had the most unique customers.

## Business Recommendations

- **Sales decisions:** use category sales comparisons to see which product lines contribute most to revenue.
- **Marketing:** use customer demographics and category patterns to build more relevant campaigns.
- **Retention:** offer loyalty programs and targeted offers to high-spending customers.
- **Seasonal planning:** look into year-end promotions and prepare inventory ahead of December.
- **Operations:** plan staffing and checkout capacity for the busy evening period.
- **Customer reach:** find ways to attract more customers to the categories with fewer unique buyers.

## Skills Demonstrated

- SQL table design and data cleaning (`DELETE`, `UPDATE`, `NULL` handling)
- Aggregations and grouping for business metrics
- CTEs and window functions (`RANK`)
- Date and time handling in MySQL
- Data validation checks
- Turning query results into business insights

## Author

**Prashant S W**
