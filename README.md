# Supermarket Sales Analysis

Generate a reproducible sample of supermarket orders, load it into MySQL and explore sales in a Jupyter notebook. The analysis answers three questions about monthly revenue, leading products and regional differences.

**Stack** · Python, Faker, MySQL, pandas, Jupyter, Matplotlib, seaborn

[Windows setup](#windows-setup) · [Architecture](#architecture) · [Evidence and results](#evidence-and-results) · [Limitations](#limitations-and-next-steps)

## Project structure

```text
scripts/
  01_generate_data.py     Seeded order generator
  02_setup_database.py    Database and sales table
  03_load_data.py         Batched inserts and repeat loads
analysis/
  sales_analysis.ipynb    SQL queries, tables and charts
sales_analysis.pdf        Earlier notebook export
requirements.txt          Python packages
```

## Windows setup

From the repository root, run these commands in PowerShell. Use a fresh environment so the project dependencies stay isolated.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start MySQL and define `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` and `DB_NAME` in a private environment. Use a fresh database and a user with setup privileges. Run from the project root. For a local MySQL instance, typical settings are `DB_HOST=localhost` and `DB_PORT=3306`. Choose your own schema name and store credentials privately.

```powershell
python scripts/01_generate_data.py
python scripts/02_setup_database.py
python scripts/03_load_data.py
jupyter lab analysis/sales_analysis.ipynb
```

Run cells in order. Verify `SELECT COUNT(*), COUNT(DISTINCT OrderID) FROM sales` and reconcile monthly sums to the table total before interpreting charts.

## Check the loaded orders

In MySQL, select the database named by `DB_NAME`. Check the row count before opening the notebook.

```sql
SELECT COUNT(*) AS orders, COUNT(DISTINCT OrderID) AS unique_orders,
       MIN(OrderDate) AS first_day, MAX(OrderDate) AS last_day
FROM sales;

SELECT DATE_FORMAT(OrderDate, '%Y-%m') AS sales_month,
       ROUND(SUM(Quantity * UnitPrice), 2) AS revenue
FROM sales
GROUP BY sales_month
ORDER BY revenue DESC
LIMIT 3;
```

A fresh load should contain **5,000 orders and 5,000 distinct IDs**. Dates should fall between October 2023 and September 2025. The generator produced identical CSV bytes on two local runs with the same dependencies. The first query should return the same counts after loading that file a second time.

## Reconcile the notebook

1. Run the connection cell, then the monthly revenue cell. Compare the highest point with the first row of the second SQL query.
2. Open the product ranking. A product selling two units at 12.50 contributes 25.00 to revenue. The data has no cost field, so a profit ranking would require more information.
3. Compare the regional heatmap total with the sum of the monthly totals. Both views aggregate the same sale amounts.

If the notebook sees different results, check its database name and restart the kernel. Use a dedicated demo database because matching order IDs are updated on repeat loads.

## Architecture

```mermaid
flowchart TD
Generator[Faker and random] --> CSV[Sales CSV] --> DB[MySQL sales table] --> SQL[Monthly and product aggregates] --> Notebook[Line chart, bars and heatmap]
```

`scripts/01_generate_data.py` generates 5,000 records per run using dates from October 2023 through September 2025 with seed 42. `02_setup_database.py` creates the schema. `03_load_data.py` sends batches of 1,000 rows using `executemany`. The notebook calculates revenue as the sum of quantity times unit price, ranks ten products and pivots region and category totals for a heatmap.

## Evidence and results

The following historical results predate the fixed dates and random seeds. Saved outputs in `analysis/sales_analysis.ipynb` (zero-based cells 2–5) span 25 month labels from October 2023 through October 2025. January 2024 leads at €62,103.66. Saucisses ranks first by revenue at €22,863.70. `sales_analysis.pdf` provides a static notebook export. These are simulated sales. The source CSV for that run is absent.

## Limitations and next steps

The loader updates matching OrderID values on repeat runs. Use a dedicated database. Pin dependency versions before comparing generated rows across environments. The historical notebook calls revenue profitability, but costs are unavailable.
