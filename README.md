# Project 3: SQL Data Analysis 🗄️

## Overview
This project uses SQL to extract business insights from the cleaned **Online Store Orders** dataset (1,200 orders, from Project 1), covering filtering, sorting, grouping, and aggregation.

## Goal
Use SQL queries to extract insights from a dataset.

## Dataset
`Online-Store-Orders-Cleaned.xlsx` — output of Project 1, loaded into a local SQLite database (`orders.db`) for querying.

## Tools Used
- Python 3
- pandas
- sqlite3

## How It Works
`sql_analysis.py` loads the cleaned Excel file into a SQLite table called `orders`, then runs each query in `queries.sql` and prints the results. SQLite was used instead of a full database server since it needs no setup and is beginner-friendly, while using real, standard SQL syntax.

## Key Findings
- Revenue and order counts are fairly evenly spread across products — no single product dominates.
- Credit Card users spend more per order on average than any other payment method.
- Delivered orders are most often driven by email referrals.
- Very few customers are repeat buyers, and one customer stands out as a clear high-value outlier.

## Files in this Repository
- `Online-Store-Orders-Cleaned.xlsx` — input dataset (from Project 1)
- `queries.sql` — all 10 SQL queries used in this analysis
- `sql_analysis.py` — Python script that loads the data into SQLite and runs the queries
- `orders.db` — the resulting SQLite database
- `README.md` — this report

## How to Run
```bash
pip install pandas openpyxl
python sql_analysis.py
```

## Author
Deepanshu — Data Analytics Intern Project 3
