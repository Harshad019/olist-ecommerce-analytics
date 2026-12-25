# Olist E-commerce Analytics

An in-progress e-commerce analytics project built with PostgreSQL SQL views and a Power BI report in DirectQuery mode with DAX measures.

## Dataset

This project uses the **Olist Brazilian E-Commerce Public Dataset** from Kaggle. Raw CSV files are not included in this repository (they are large and excluded via `.gitignore`). Download them from Kaggle and check the dataset license on its Kaggle page before use.

## Tech Stack

- PostgreSQL
- SQL views
- Power BI (DirectQuery)
- DAX

## What Is in the Repo

- `fix_bi_fact_sales.sql` — Drops and recreates `bi_fact_sales` without the raw payments join and compares row count and revenue against `olist_order_items_dataset`.
- `Source/project assets/BIViews.txt` — PostgreSQL BI view definitions (`bi_dim_product`, `bi_fact_review_latest`, `bi_fact_order`, `bi_fact_sales`, `bi_payments_order`).
- `Source/project assets/CopyCSV.txt` — PostgreSQL `COPY` commands for loading the raw CSV files (and a geolocation SQL split example).
- `Source/project assets/DateDim.txt` — DAX definition for the `DimDate` table.
- `Source/project assets/DAX Measures.txt` — DAX measures for revenue, orders, customers, delivery, reviews, payments, sellers, and drillthrough.
- `Source/project assets/ecom.pbix` — Power BI Desktop report file (DirectQuery; holds no imported dataset rows).
- `Source/project assets/ForeignKey.txt` — Foreign key constraints linking the raw Olist tables.
- `Source/project assets/Index.txt` — Indexes on join and filter columns.
- `Source/project assets/Project.txt` — Combined table creation and `COPY` script draft.
- `Source/project assets/Report Views.txt` — Planned Power BI report pages and visuals.
- `Source/project assets/Sample Table.txt` — Small scratch/sample SQL table file (`employees`).
- `Source/project assets/Steps To Follow.txt` — End-to-end setup steps from database load to Power BI report.
- `Source/project assets/Tables.txt` — Raw table DDL statements for the Olist CSVs.

## Planned Report Pages

1. Overview
2. Sales Trends
3. Category & Product
4. Customer Geo
5. Delivery & Logistics
6. Reviews
7. Payments
8. Sellers
9. Drillthrough

## Data Quality Finding

The original `bi_fact_sales` view started from `olist_order_items_dataset` and performed a `LEFT JOIN` to `olist_order_payments_dataset` on `order_id`. Because orders can have multiple payment rows, order items were duplicated and full order payment values were repeated across items.

Measured on the raw CSVs:

- **Item rows:** `117,604` vs correct `112,650`
- **Revenue (`SUM(price)`):** `14,209,250.31` vs correct `13,591,643.70` (+4.54%)
- **Payment value:** overcounted by +26.9%

**Fix:** `fix_bi_fact_sales.sql` removes the raw payments join and payment columns (`payment_type`, `payment_installments`, `payment_value`) from `bi_fact_sales`. Payment analysis uses the existing `bi_payments_order` view (one row per `order_id`), linked to `bi_fact_sales` on `order_id`.

## Status

In progress. SQL views, DAX measures and report design are written. The payments fix is in `fix_bi_fact_sales.sql` and has not yet been applied to the Power BI report. No revenue figures from the report are published here.

## How to Run

1. Download the Olist dataset from Kaggle and extract the CSV files.
2. Create a PostgreSQL database (e.g., `olist_db`).
3. Create the raw tables using `Source/project assets/Tables.txt`.
4. Load the CSV files into the raw tables (see `Source/project assets/CopyCSV.txt`; update paths for your machine).
5. Add foreign keys and indexes using `Source/project assets/ForeignKey.txt` and `Source/project assets/Index.txt`.
6. Create the BI views from `Source/project assets/BIViews.txt`.
7. Run `fix_bi_fact_sales.sql` against `olist_db` and verify the final check query shows matching counts and totals for `raw items` and `bi_fact_sales`.
8. Open `Source/project assets/ecom.pbix` in Power BI Desktop, connect to PostgreSQL in DirectQuery mode, load `bi_payments_order`, relate it to `bi_fact_sales` on `order_id` (one-to-many, single direction), Refresh, and update the payment measures and Payments page visuals.
