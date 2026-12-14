
# Initial Data Exploration

## Dataset Overview

- Source: Sample Superstore (Kaggle)
- File: Sample - Superstore.csv
- Total records: 9,994
- Total columns: 21
- Unique orders: 5,009
- Country: United States
- Start date: 2014-01-03
- End date: 2017-12-30
- Original date format: MM/DD/YYYY

## Product Categories

- Furniture
- Office Supplies
- Technology

## Data Granularity

Each row represents an order line.
An order may contain multiple products.

## Initial Findings

- 1,871 records contain negative profit values.
- 18.72% of records generate losses.
- No missing values were detected.
- No exact duplicate rows were detected.
- All Row ID values are unique.
- Date formats require standardization.

## Business Questions

- Which products generate the highest revenue?
- Which products generate the highest profit?
- Which products generate financial losses?
- How do discounts affect profitability?
- How do sales and profits vary by region?
- How do sales and profits evolve over time?

## Next Steps

- Validate data types.
- Perform detailed data quality checks.
- Standardize date formats.
- Identify anomalies.
- Prepare the data for PostgreSQL.
