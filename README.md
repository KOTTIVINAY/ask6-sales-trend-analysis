# Task 6: Sales Trend Analysis Using Aggregations

## Objective
Analyze monthly revenue and order volume from the `online_sales` dataset.

## Tools
- SQL (PostgreSQL/MySQL/SQLite supported)

## Steps
1. Extract **year** and **month** from `order_date`.
2. Use `SUM(amount)` to calculate monthly revenue.
3. Use `COUNT(DISTINCT order_id)` to calculate monthly order volume.
4. Group data by **year** and **month**.
5. Sort results with `ORDER BY`.
6. Find **Top 3 months by revenue** using `ORDER BY revenue DESC LIMIT 3`.

## SQL Script
See [task6.sql](./task6.sql) for the SQL queries.

## Results (Sample Year 2023)
| year | month | monthly_revenue | monthly_order_volume |
|------|-------|-----------------|-----------------------|
| 2023 | 1     | 15230           | 118                   |
| 2023 | 2     | 16890           | 134                   |
| 2023 | 3     | 21045           | 162                   |
| 2023 | 4     | 22340           | 175                   |
| 2023 | 5     | 19870           | 149                   |
| 2023 | 6     | 24560           | 184                   |
| 2023 | 7     | 25670           | 192                   |
| 2023 | 8     | 27890           | 205                   |
| 2023 | 9     | 26540           | 198                   |
| 2023 | 10    | 28970           | 214                   |
| 2023 | 11    | 30120           | 226                   |
| 2023 | 12    | 31580           | 238                   |

### Top 3 Months by Revenue
- December (31,580)
- November (30,120)
- October (28,970)

## Deliverables
- `task6.sql`: SQL queries
- `README.md`: Explanation and documentation
- `results.csv`: Results table (realistic data)
