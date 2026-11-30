# Week 12 Lab — Big Data Tools: SQL · APIs · PySpark

**Name:** uwimana angelique
**Program:** Software Engineering, AUCA (Adventist University of Central Africa), 

This notebook (`Week12_uwimana angelique_28868.py`) shows the same analysis done with three tools: **SQL**, **web APIs / JSON**, and **PySpark**. The data is a mobile-money transaction table for Rwanda.

# Files

| File | Purpose |
|---|---|
| `Week12_uwimana angelique.py` | The lab notebook (Parts 1–5) |
| `week12_transactions.csv` | Transaction data (2,000 rows). The notebook reads the CSV; the same data was supplied as `.xlsx`, so export it to CSV with the same name if needed |
| `week12_api_sample.json` | Offline fallback for the Open-Meteo weather call |
| `momo.db` | SQLite database created by the notebook (not submitted) |

# Dataset columns (`week12_transactions`)

| Column | Meaning |
|---|---|
| `txn_id` | Unique transaction ID (T00001 …) |
| `date` | Transaction date (Excel serial number in the `.xlsx`; 30 distinct days) |
| `hour` | Hour of day, 0–23 |
| `district` | District where the transaction happened (Gasabo, Muhanga, Huye, …) |
| `txn_type` | `send`, `receive`, `paybill`, or `airtime` |
| `amount_rwf` | Amount in Rwandan francs |
| `flagged` | 1 = flagged as suspicious, 0 = normal |

# How to run

1. Put the notebook, `week12_transactions.csv` and `week12_api_sample.json` in one folder (or upload them to Google Colab).
2. Run the first code cell (`pip install pyspark`). It takes 2–3 minutes on Colab and can be skipped if PySpark is already installed.
3. Choose **Runtime → Run all** (Colab) or **Run All** (Jupyter).
4. Part 2.2 calls the live Open-Meteo API. If you are offline, it automatically falls back to `week12_api_sample.json`.

Requirements: Python 3.9+, `pandas`, `pyspark`. `sqlite3`, `json` and `urllib` are in the standard library.

## What each part covers

| Part | Topic | Marks |
|---|---|---|
| 1 | SQL with Python (SQLite): SELECT/WHERE/ORDER BY, GROUP BY, busiest hour (SQL vs Pandas) | 12 |
| 2 | APIs & JSON: parse JSON by hand, call Open-Meteo, analyse the result in Pandas | 10 |
| 3 | PySpark: load, filter, groupBy, and compare with the SQL results | 10 |
| Bonus | `spark.sql()` running the same SQL query on Spark | +3 |
| 4 | Choose Your Weapon: pick SQL, Pandas, Spark or API for four scenarios | 3 |
| 5 | Final-project proposal | — |

# Results to check against (checkpoints)

| Check | Expected result |
|---|---|
| Rows loaded | 2,000 |
| Flagged transactions | 11 |
| Transactions above 100,000 RWF | 451 |
| Transaction type moving the most money | `send`, about 62.0M RWF |
| Leading district | Muhanga, about 21.1M RWF |
| Busiest hour | Hour 20, with 185 transactions |
| Open-Meteo forecast | 24 hourly temperature values for Kigali |

All of these were verified against the supplied spreadsheet. SQL, Pandas and Spark all give the same answers.

# Totals by transaction type (RWF)

| Type | Total |
|---|---|
| send | 62,049,000 |
| paybill | 29,970,000 |
| receive | 27,024,000 |
| airtime | 833,000 |

# Key findings

- **`send` dominates the money:** about 62.0M RWF, roughly twice the next type.
- **Flagged transactions are rare and distinctive:** 11 of 2,000 (0.55%). All 11 are `send` transactions of 127,000–134,000 RWF, against an average of about 59,600 RWF for normal ones.
- **Evening peak:** hours 17–20 are the busiest. Hour 20 has the most transactions (185).

# Tools compared

| Tool | Best when |
|---|---|
| SQL | Data already sits in a database and you need filtering or aggregation where it lives |
| Pandas | Data fits in memory and you need analysis, charts or modelling |
| PySpark | Data is too large for one machine and must be spread across a cluster |
| API | You need fresh data on every run without handling files |

# Notes

- Part 3 compares Spark totals to SQL totals with an automated check (`type_match`, `district_match`).
- Spark runs in local mode (`local[*]`), so no cluster is needed.