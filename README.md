# Data Engineering Projects

Portfolio projects built as part of a structured Data Engineering interview-prep program, focused on real-world data cleaning, ETL pipeline design, and SQL analytics — the core skills used in Data Engineering roles.

---

## Project 1: Sales / E-commerce ETL Pipeline
**Folder:** `project-1-etl-pipeline/`
**Tools:** Python, Pandas

An end-to-end ETL (Extract, Transform, Load) pipeline that takes raw, messy e-commerce order data and produces a clean, analysis-ready dataset.

**What it does:**
- **Extract:** Loads raw order data and a separate customer reference table from CSV files
- **Transform:**
  - Detects and removes duplicate orders based on business logic (same customer + product + date), not just exact row matches
  - Cleans inconsistent text formatting (mixed casing, extra whitespace) in product and region fields
  - Fills missing prices using product-specific averages (via `groupby().transform()`), avoiding distortion from unrelated products
  - Drops records with unrecoverable missing data (e.g., missing order quantity), with documented reasoning
  - Converts data types (text dates → datetime, float → int where appropriate)
  - Merges order and customer data using a **left join**, deliberately chosen over inner join to avoid silently dropping real transactions with unmatched customer records
  - Adds calculated fields (e.g., total order value)
- **Analyze:** Revenue breakdowns by region and product, and a region × product pivot table
- **Load:** Exports the cleaned dataset to a new CSV file

**Key design decision:** Missing values and duplicates were handled based on what they represent in the data, not with a single blanket rule — e.g., prices were filled using product-specific context, while unrecoverable fields were dropped rather than guessed, to avoid corrupting downstream revenue calculations.

---

## Project 2: SQL-Heavy Analytics
**Folder:** `project-2-sql-analytics/`
**Tools:** SQL (SQLite), Python (for database setup)

A set of analytical SQL queries solving real business questions against a relational database of customers, products, and orders.

**What it covers:**
- Multi-table joins with aggregation (total spend per customer)
- Window functions — `RANK()`, `DENSE_RANK()`, `ROW_NUMBER()` — to rank customers within each region, with correct handling of tied values
- Common Table Expressions (CTEs) to filter on window function results (not possible directly in a single `WHERE` clause)
- `LAG()` for month-over-month revenue comparison per product
- A security-focused SQL **View** demonstrating column-level data access control — exposing only non-sensitive fields to a hypothetical downstream team

**Key design decision:** Window function results can't be filtered directly in the same query level as a `WHERE` clause, since window functions execute after `WHERE`. Queries were structured using layered CTEs to calculate, then rank, then filter — a pattern directly applicable to real analytics and interview questions (e.g., "find the top N per group").

---

## About
Both projects were built with an emphasis on understanding *why* each technical decision was made — not just producing working code — including trade-offs between approaches (e.g., join types, imputation strategies, duplicate detection logic).