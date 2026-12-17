# E-commerce Sales Analysis (Python + MySQL)

Analysis of a Brazilian online marketplace (Olist) to understand revenue, product performance, customers and delivery.

**Summary:** Analysed 96,478 delivered orders (R$13.2M product revenue, excluding shipping) from Olist. The top 10 categories give 62.4% of revenue and São Paulo alone 38.3%. 8.1% of orders arrive late and only 3.0% of customers buy again.

## Business questions
- How much revenue and how many orders does the business have?
- How do sales change month by month?
- Which categories and states drive revenue?
- How fast are orders delivered, and how often are they late?
- How do customers pay, and how many come back?

## Dataset
- Olist Brazilian E-commerce dataset from Kaggle:
  https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The CSV files are not included in this repository because of their size. Download them from the link above.

## How to run

1. Install Python packages: `pip install -r requirements.txt`
2. Install MySQL and make sure the server is running on `localhost:3306`.
3. Download the Olist dataset from Kaggle and keep the CSV files in your `Downloads` folder (or change `search_root` in the first code cell).
4. Open `ecommerce_sales_analysis.ipynb` in Jupyter and run all cells.
5. When asked, enter your MySQL password. It is not stored in the notebook.

The first cell copies the CSVs into an `olist_data` folder, and the notebook then loads them into a MySQL database called `olist`.

## Tools
Python (pandas, matplotlib), MySQL (joins, CTEs, window functions), Jupyter Notebook, MySQL Workbench

## Dataset
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Only delivered orders are analysed.
All money values are in Brazilian reais (R$). Revenue means product price only and excludes shipping (`freight_value`).

## Key findings
- **Revenue and orders:** Total revenue is R$13,221,498.11 from 96,478 delivered orders, with an average order value of R$137.04.
- **Trend:** Revenue grew from R$111,798.36 in January 2017 to R$838,576.64 in August 2018. The best month was November 2017, possibly due to Black Friday sales.
- **Categories:** The top category is health_beauty (9.3% of revenue). The top 10 categories give 62.4% of revenue.
- **Geography:** SP (state) alone brings 38.3% of revenue.
- **Delivery:** Average delivery takes 12.6 days, and 8.1% of orders arrive later than promised.
- **Payments:** credit_card is the most used payment method (78.5% of payment value).
- **Loyalty:** Only 3.0% of customers order more than once.

## Recommendations
- **Focus on top categories:** prioritise stock, ads and seller support for the top 10 categories, and review the weakest ones before spending more on them.
- **Prepare for peak season:** revenue peaked in November 2017, so prepare stock, delivery capacity and ad budget before November each year.
- **Reduce dependence on one state:** SP brings 38.3% of revenue, so protect this market and test promotions or faster delivery in other states.
- **Improve delivery reliability:** work with carriers on the slowest routes and give more realistic delivery dates, because late delivery hurts satisfaction and repeat purchases.
- **Build customer loyalty:** send follow-up emails and offer a small discount on the second purchase, since only 3.0% of customers order again.
- **Keep credit card checkout smooth:** credit cards make up 78.5% of payment value, so keep this checkout fast and offer clear installment options.

## Screenshots

### Notebook charts (Python)
**Monthly revenue trend**
![Monthly revenue](screenshots/monthly_revenue.png) 

*Revenue grew from R$111,798.36 in January 2017 to a peak of R$987,765.37 in November 2017. After a dip in December 2017, it stayed between roughly R$0.8M and R$1.0M until August 2018.*

**Top 10 categories by revenue**
![Top categories chart](screenshots/nb_top_categories.png)

*health_beauty (R$1,233,131.72, 9.3% of revenue) and watches_gifts (R$1,166,176.98, 8.8%) lead. The top 10 categories together give 62.4% of revenue.*

**Top 10 states by revenue**
![Top states chart](screenshots/nb_top_states.png)

*SP brings R$5,067,633.16 (38.3% of revenue), far ahead of RJ (13.3%) and MG (11.7%).*

### SQL queries and results (MySQL Workbench)

All 11 queries are in [queries_mysql.sql](queries_mysql.sql). All revenue values are in R$ and exclude shipping.

| # | Query | What it answers | Result |
|---|---|---|---|
| 1 | Order status breakdown | How many orders are in each status? | 96,478 of 99,441 orders are delivered |
| 2 | KPIs | Total revenue, orders, average order value | R$13,221,498.11, 96,478 orders, R$137.04 |
| 3 | Monthly revenue | How does revenue change month by month? | R$111,798.36 (Jan 2017) to R$838,576.64 (Aug 2018) |
| 4 | Month-over-month growth (CTE + LAG) | What is the monthly growth rate? | See below |
| 5 | Best month | Which month earned the most? | 2017-11, R$987,765.37 |
| 6 | Top 10 categories with revenue share | Which categories drive revenue? | health_beauty is top at 9.3% |
| 7 | Top 10 states with revenue share | Which states drive revenue? | SP brings 38.3% |
| 8 | Delivery performance | How fast, and how often late? | See below |
| 9 | Payment methods | How do customers pay? | credit_card is 78.5% of payment value |
| 10 | Repeat customers | How many customers order again? | 2,801 of 93,358 (3.0%) |
| 11 | Top 10 customers by spend (RANK) | Who are the biggest customers? | See below |

Query 9 uses delivered orders only, like the other queries. Its total is higher than R$13.2M because payment_value includes shipping, while revenue is product price only.

#### Query 4: Month-over-month growth (CTE + LAG)

```sql
WITH monthly AS (
    SELECT DATE_FORMAT(o.order_purchase_timestamp, '%Y-%m') AS month,
           SUM(oi.price) AS revenue
    FROM orders o
    JOIN order_items oi ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
      AND o.order_purchase_timestamp >= '2017-01-01'
      AND o.order_purchase_timestamp <  '2018-09-01'
    GROUP BY month
)
SELECT month,
       ROUND(revenue, 2) AS revenue,
       ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) * 100
             / LAG(revenue) OVER (ORDER BY month), 1) AS growth_pct
FROM monthly
ORDER BY month;
```

First rows of the result (the first month has no previous month, so growth is NULL):

| month | revenue (R$) | growth_pct |
|---|---|---|
| 2017-01 | 111,798.36 | NULL |
| 2017-02 | 234,223.40 | 109.5 |
| 2017-03 | 359,198.85 | 53.4 |

![Query 4 in MySQL Workbench](screenshots/q4_monthovermonth.png)

#### Query 8: Delivery performance

```sql
SELECT ROUND(AVG(TIMESTAMPDIFF(SECOND, order_purchase_timestamp,
                               order_delivered_customer_date) / 86400), 1) AS avg_delivery_days,
       ROUND(SUM(order_delivered_customer_date > order_estimated_delivery_date)
             * 100 / COUNT(*), 1) AS late_delivery_pct
FROM orders
WHERE order_status = 'delivered'
  AND order_delivered_customer_date IS NOT NULL;
```

| avg_delivery_days | late_delivery_pct |
|---|---|
| 12.6 | 8.1 |

![Query 8 in MySQL Workbench](screenshots/q8_deliveryPerformance.png)

#### Query 11: Top 10 customers by spend (RANK window function)

```sql
SELECT customer_unique_id, total_spent, spend_rank
FROM (
    SELECT c.customer_unique_id,
           ROUND(SUM(oi.price), 2) AS total_spent,
           RANK() OVER (ORDER BY SUM(oi.price) DESC) AS spend_rank
    FROM orders o
    JOIN customers c ON o.customer_id = c.customer_id
    JOIN order_items oi ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
) AS ranked
WHERE spend_rank <= 10
ORDER BY spend_rank;
```

Top rows of the result (customer IDs shortened):

| customer_unique_id | total_spent (R$) | spend_rank |
|---|---|---|
| 0a0a9211... | 13,440 | 1 |
| da122df9... | 7,388 | 2 |
| 763c8b1c... | 7,160 | 3 |
| dc4802a7... | 6,735 | 4 |

## How to run

### Python notebook
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and put the CSV files in a folder named `data/` next to the notebook.
2. Install the libraries:
```bash
pip install -r requirements.txt
```
3. Open `ecommerce_sales_analysis.ipynb` and run all cells.

### MySQL queries (MySQL 8.0+)
1. In MySQL Workbench, create a database: `CREATE DATABASE olist;`
2. Right-click the `olist` schema, choose **Table Data Import Wizard**, and import each CSV into a new table with the name shown below.
3. Check that date columns such as `order_purchase_timestamp` are imported as `DATETIME`, because the queries use date functions on them.
4. Run the queries in `queries_mysql.sql`.

| CSV file | Table name |
|---|---|
| olist_orders_dataset.csv | orders |
| olist_order_items_dataset.csv | order_items |
| olist_customers_dataset.csv | customers |
| olist_products_dataset.csv | products |
| olist_order_payments_dataset.csv | payments |
| product_category_name_translation.csv | category_translation |

## Limitations
- The dataset covers orders from late 2016 to October 2018. Monthly trends use only full months (January 2017 to August 2018), because 2016 has very few orders and the last months of 2018 are incomplete.
- Only delivered orders are analysed, so canceled and unfinished orders are excluded.
- Revenue uses product price and excludes shipping (`freight_value`). It does not account for discounts or refunds.
- There is no cost data, so profit cannot be calculated.
- The data comes from one marketplace in Brazil, so the findings may not apply to other markets.
- The repeat customer rate (3.0%) covers a short period of about two years, and customers could have returned later.
- Late deliveries are measured against the estimated delivery date given at purchase, not against what customers expected.

## Files
- `ecommerce_sales_analysis.ipynb`: full analysis with explanations and charts
- `queries_mysql.sql`: all SQL queries for MySQL
- `screenshots/`: charts and query results
- `requirements.txt`: Python libraries needed for the notebook
