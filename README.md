# Supermarket Sales Analysis

Which months, products and region–category combinations generate the most revenue in a synthetic store dataset?

**Stack** · Python, Faker, MySQL, pandas, Jupyter, Matplotlib, seaborn

## Architecture

```mermaid
flowchart TD
Generator[Faker and random] --> CSV[Sales CSV] --> DB[MySQL sales table] --> SQL[Monthly and product aggregates] --> Notebook[Line chart, bars and heatmap]
```

`scripts/01_generate_data.py` generates 5,000 records per run using dates from October 2023 through September 2025 with seed 42. `02_setup_database.py` creates the schema. `03_load_data.py` sends batches of 1,000 rows using `executemany`. The notebook calculates revenue as the sum of quantity times unit price, ranks ten products and pivots region and category totals for a heatmap.

## Evidence and results

The following historical results predate the fixed dates and random seeds. Saved outputs in `analysis/sales_analysis.ipynb` (zero-based cells 2–5) span 25 month labels from October 2023 through October 2025. January 2024 leads at €62,103.66. Saucisses ranks first by revenue at €22,863.70. `sales_analysis.pdf` provides a static notebook export. These are simulated sales. The source CSV for that run is absent.

## Local setup

Use PowerShell from the repository root. Create a virtual environment with `python -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`.

Start MySQL and define `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` and `DB_NAME` in a private environment. Use a fresh database and a user with setup privileges. Run from the project root.

```powershell
python -m pip install pandas Faker mysql-connector-python python-dotenv jupyterlab matplotlib seaborn
python scripts/01_generate_data.py
python scripts/02_setup_database.py
python scripts/03_load_data.py
jupyter lab analysis/sales_analysis.ipynb
```

Run cells in order. Verify `SELECT COUNT(*), COUNT(DISTINCT OrderID) FROM sales` and reconcile monthly sums to the table total before interpreting charts.

## Limitations and next steps

The loader updates matching OrderID values on repeat runs. Use a dedicated database. Pin dependency versions before comparing generated rows across environments. The historical notebook calls revenue profitability, but costs are unavailable.
