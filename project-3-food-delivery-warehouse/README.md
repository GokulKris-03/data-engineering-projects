# Food Delivery Data Warehouse

An end-to-end data engineering project: messy raw food-delivery data is cleaned with Pandas, loaded into PostgreSQL, modelled as a star schema, checked with automated data quality tests, and queried to answer business questions.

> **Note:** the dataset is synthetic (about 3,000 orders), generated for this project with realistic data problems built in. It is not real company data.

## Business problem

A food delivery company's operational data is spread across separate tables and is untrustworthy: app retries create duplicate orders, the same city is spelled several ways, delivery times are missing or impossible, and dates arrive in mixed formats. Leadership wants reliable answers to questions such as:

- Which cities and restaurants generate the most revenue?
- What share of deliveries are late?
- When are the peak order hours?
- How does revenue change month over month?

## Pipeline

```
Raw CSV files (orders, customers, restaurants, delivery partners)
        |
        v
Pandas cleaning  ->  PostgreSQL staging tables (stg_*)
        |
        v
Star schema: dim_customer, dim_restaurant, dim_partner, dim_date -> fact_orders
        |
        v
Data quality checks  ->  SQL analytics
```

## Data problems and how each was handled

| Problem | Fix |
|---|---|
| Exact duplicate rows and app-retry duplicates (same customer, restaurant and time, new order ID) | One `drop_duplicates` on the business key. Exact duplicates are a subset of these, so one pass removes both |
| Same city spelled many ways (`bangalore`, `BANGALORE`, ` Bangalore`, `Bengaluru`) | Strip whitespace and Title Case, then map different names of the same city (Bengaluru to Bangalore, Bombay to Mumbai, New Delhi to Delhi) |
| Impossible delivery times (zero or negative) | Converted to missing, because the rest of the order is still valid |
| Missing delivery times | Filled with that restaurant's own average (not a company-wide average) |
| Missing ratings | Left as NULL. A missing rating means the customer did not rate, so inventing a number would be misleading. SQL `AVG` skips NULLs |
| Day-first dates such as `21-01-2024 16:12` | Parsed explicitly with `dayfirst=True`, because `05-06-2024` could otherwise be read as May 6 or June 5 |

## Warehouse design (star schema)

```
dim_customer ----+
dim_restaurant --+
                 +---- fact_orders
dim_partner -----+
dim_date --------+
```

| Table | Grain / contents |
|---|---|
| `fact_orders` | One row per order: order ID, foreign keys to every dimension, `order_datetime`, and the measures `order_value`, `delivery_time_mins`, `rating` |
| `dim_customer` | One row per customer: name, city, signup date |
| `dim_restaurant` | One row per restaurant: name, city, cuisine |
| `dim_partner` | One row per delivery partner: name, vehicle type |
| `dim_date` | One row per calendar day of 2024 (366 rows): year, month, month name, day, weekday, weekend flag |

Design decisions:

- **`dim_date` has every day of the year**, including days with no orders, so reports can show zero-sales days instead of silently skipping them.
- **`fact_orders` links to `dim_date` through an integer `date_key` (YYYYMMDD)** and also keeps the full `order_datetime`, so hour-of-day analysis is still possible.
- **Foreign keys** make PostgreSQL reject any order that points to a customer, restaurant or partner that does not exist.
- **Staging tables** separate "did the data load correctly" from "is the model correct".
- Money is stored as `NUMERIC(10,2)` (exact), not floating point.

## Data quality checks

Ten checks run after the build and must all pass:

- Row counts for every dimension and the fact table
- No duplicate orders
- No missing delivery times
- No zero or negative delivery times
- Every order has a matching customer
- Every order date exists in `dim_date`

These checks caught a real issue during development: 184 delivery times had not been filled, because a cleaning step had not reached the saved file. The fix was applied and the checks passed afterwards.

## Analytics

Business questions answered in SQL:

- Revenue and order count by city
- Top 3 restaurants by revenue in each city (`RANK() OVER (PARTITION BY ...)`)
- Late-delivery rate by city (late = more than 45 minutes)
- Peak order hours
- Weekend vs weekday revenue (joins `dim_date`)
- Month-over-month revenue growth (`LAG()`)
- Average rating by cuisine

## Sample results

### Revenue by city

| City | Orders | Revenue | Avg order value |
|---|---|---|---|
| Pune | 604 | 482,957.40 | 799.60 |
| Delhi | 557 | 435,203.31 | 781.33 |
| Bangalore | 511 | 430,832.47 | 843.12 |
| Hyderabad | 467 | 387,819.07 | 830.45 |
| Mumbai | 452 | 365,396.47 | 808.40 |
| Chennai | 409 | 339,906.60 | 831.07 |

### Late deliveries (more than 45 minutes)

| City | Orders | Late orders | Late % |
|---|---|---|---|
| Chennai | 409 | 89 | 21.8 |
| Bangalore | 511 | 111 | 21.7 |
| Pune | 604 | 112 | 18.5 |
| Mumbai | 452 | 83 | 18.4 |
| Delhi | 557 | 95 | 17.1 |
| Hyderabad | 467 | 73 | 15.6 |

*Results come from synthetic data; differences between cities are random.*

## Tech stack

Python, Pandas, PostgreSQL 14, psycopg2, SQL (CTEs, window functions), Jupyter Notebook, Git/GitHub.

## How to run

1. Install PostgreSQL and create a database named `food_delivery_dw`.
2. Install the dependencies: `pip install pandas psycopg2-binary`.
3. Put the four raw CSV files in the project folder.
4. Open `food_delivery_warehouse.ipynb` and run the cells in order: clean, load staging, build dimensions, build the fact table, run the checks, run the analytics.

Set the database password through your own environment or notebook settings. Do not commit real credentials.

## What I would add next

- Automate the full rebuild so it is safe to re-run end to end
- Schedule it with Airflow
- Load new data incrementally instead of rebuilding everything
