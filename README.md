# Data Engineering Practice Projects

My practice files from learning Python, pandas and SQL. These are exercises and notes, not finished projects.

## Python

| File | What it covers |
|---|---|
| `first.py` | Loops, `try`/`except`, functions, coin flip and election simulations |
| `pp.py` | Functions, `while` and `for` loops, variable scope, boolean logic |
| `Working_with_Databbases.py` | SQLite connections, tables and inserts |
| `scrape_&_parse.py` | Web scraping with `urllib`, regular expressions, Beautiful Soup and MechanicalSoup |
| `Retail.py` | Merging, cleaning and charting retail customer and order data |
| `Customer.py` | Loading an Excel file with pandas |

## Notebooks

| File | What it covers |
|---|---|
| `luke1.ipynb` | Python basics through to pandas and Matplotlib, using job posting data |
| `Practice.ipynb` | Conditions, loops, functions and classes |
| `Netflix Watchlist.ipynb` | Classes and objects with a small watchlist app |
| `ROCT.ipynb` | Retail analysis: products, locations, seasons, shipping and subscriptions |
| `09_Pandas_Exporting_Data.ipynb` | Exporting data to CSV, Excel, SQL and Parquet |
| `18_Matplotlib_Box_Plots.ipynb` | Salary distributions with box plots |
| `Tests.ipynb` | Quick checks |

Notebooks `09` and `18` come from Luke Barousse's [Python Data Analytics Course](https://github.com/lukebarousse/Python_Data_Analytics_Course).

## SQL

| File | What it covers |
|---|---|
| `SQL/Zacrac SQL.sql` | PostgreSQL basics: creating and altering tables, filtering, aggregation, `CASE` |
| `SQL/parch_porsey.sql`, `SQL/parch_porsey_analysis.sql` | Joins and subqueries on the Parch and Posey database |
| `SQL/porsh.sql`, `SQL/porshas.sql` | Database setup and a first query |
| `SQL/Luke.sql` | Job posting data in CSV format, not SQL |
| `SQL/MotherDuc*`, `SQL/MotherDuk*` | Saved MotherDuck notebook pages (HTML), not SQL scripts |

## How to run

```bash
git clone https://github.com/Badmosa/DE-Practice-Projects.git
cd DE-Practice-Projects
pip install pandas openpyxl matplotlib seaborn jupyter datasets sqlalchemy beautifulsoup4 mechanicalsoup
python first.py
```

- `Retail.py`, `Customer.py` and `ROCT.ipynb` read Excel files from my computer. Those files are not in this repo, so these will not run as they are.
- The files in `SQL/` are notes. Run one query at a time instead of the whole file.

## Author

**Badmos Adesola Ayomide**, Data Engineer
[LinkedIn](https://linkedin.com/in/badmosayomide) · [Portfolio](https://datascienceportfol.io/badmosayomide02)
