# Week 12 Lab: What We Did

**Name:** ______  **Student ID:** ______  **Program:** ______
**Course:** AUCA · Introduction to Big Data Analytics

This README records how the Week 12 lab was completed: what each step was, what it showed, and what went wrong along the way.

## 1. The goal

Answer one question, **"Which type of transaction moves the most money?"**, in three tools (SQL, Pandas, PySpark) and confirm that all three agree. Then pull data from an API, compare the tools, and plan a final project.

## 2. Files

| File | Purpose |
|---|---|
| `Week12_YourName.ipynb` | The finished notebook (rename with your name) |
| `week12_transactions.csv` | 2,000 mobile-money transactions |
| `week12_api_sample.json` | Offline copy of an Open-Meteo Kigali forecast |
| `README.md` | This summary |

## 3. Step-by-step: what we did

### Step 0: Understand the data first
Before any query, we profiled the CSV:

| Check | Result |
|---|---|
| Rows × columns | 2,000 × 7 |
| Missing values | 0 |
| Duplicate `txn_id` | 0 |
| `amount_rwf` range | 500 to 180,000 (no negative or absurd values) |
| `flagged` | 0 or 1 only |

The data was clean, so the lab was about asking questions, not repairing data.

### Part 1: SQL
- **1.1** Top 5 `send` transactions above 100,000 RWF (`SELECT`, `WHERE`, `ORDER BY ... DESC`, `LIMIT`). Several tied at 139,000; the largest was 140,000.
- **1.1(b)** Flagged transactions: **11** of 2,000 (0.55%), so flags are rare.
- **1.2** `GROUP BY`: `send` moved the most (**62,049,000 RWF**), but `paybill` had the largest average (about 90.8k). Muhanga led the districts (**21,076,000 RWF**), narrowly ahead of Gasabo.
- **1.3** Busiest hour: **20 (8 PM) with 185 transactions**. The same result was reproduced in Pandas with `groupby("hour").size()` and checked with `assert`.

### Part 2: APIs and JSON
- Learned `json.loads` (from a string) vs `json.load` (from a file).
- Called the Open-Meteo API inside `try/except`, with the offline JSON as backup.
- Results on the provided sample: 24 hourly readings, max 27.9 °C, min 15.9 °C, hottest hour `2026-11-22T14:00`, mean 21.14 °C, **7 hours at or above 25 °C** (the 17:00 reading is exactly 25.0, so `>=` matters).

### Part 3: PySpark
- Started a local Spark session and loaded the CSV with `header=True, inferSchema=True`.
- Counted transactions above 100,000 RWF: **451**.
- Grouped totals by type and district; the totals were **identical to SQL**, proved with an `assert`.
- Bonus: `createOrReplaceTempView` let us run the *same SQL text* in Spark with `spark.sql(...)`.

### Part 4: Choose your weapon
Decision rule: ask **how big** the data is, **where it lives**, and **what must be done with it**.

| Scenario | Tool |
|---|---|
| Government PostgreSQL database, monthly totals | SQL |
| 40,000-row CSV, cleaning, charts, regression | Pandas |
| 40 TB of call records on a cluster | Spark |
| Dashboard needing today's weather automatically | API |

### Part 5: Project proposal
Drafted a template. Key point: with only 11 flagged of 2,000, a model that always predicts "not flagged" scores 99.45% accuracy and catches nothing, so precision and recall matter more than accuracy.

## 4. Problems we hit and how we fixed them

| Problem | Cause | Fix |
|---|---|---|
| `JAVA_GATEWAY_EXITED` when starting Spark | Java missing, too old, or not on PATH. PySpark 4 needs Java 17 or 21 | Installed Temurin JDK 17 (`winget install EclipseAdoptium.Temurin.17.JDK`), checked `java -version` and `JAVA_HOME`, restarted the terminal and editor |
| `FutureWarning`: PySpark and pandas 3 | Pandas is newer than the PySpark version tested with | Harmless; can hide with `warnings.filterwarnings("ignore", category=FutureWarning)` |
| `PyArrow >= 18.0.0 must be installed` | Arrow is optional for `toPandas()` | Harmless; `pip install pyarrow` removed it |
| `NameError: name 'sdf' is not defined` | Kernel restarted; the cell creating `sdf` had not run | Run cells in order, or use **Restart and Run All** |
| `NameError: name 'by_district' is not defined` | Exercise 1.2(b) had not run, and 3.3(c) depends on it | Run Exercise 1.2(b) first (or make 3.3(c) self-contained) |

**Lesson:** a notebook remembers the order cells were *run*, not the order on the page. A cell can only use names created by cells that ran before it.

## 5. Checkpoints (all matched)

| Check | Expected | Got |
|---|---|---|
| Flagged transactions | 11 | 11 |
| `send` total | about 62.0M | 62,049,000 |
| Top district | Muhanga, about 21.1M | Muhanga, 21,076,000 |
| Busiest hour | 20, with 185 | 20, with 185 |
| Transactions above 100,000 RWF | 451 | 451 |
| SQL vs Pandas vs Spark | agree | identical |

## 6. What we learned

- **SQL** describes *what* you want; `GROUP BY` is the Week 3 accumulator done per group.
- **Pandas and Spark** answer the same question with different syntax (`groupby` / `groupBy`), and the results must match.
- **Spark** is lazy: transformations (`filter`, `groupBy`) build a plan; actions (`count`, `show`, `toPandas`) run it.
- **Always inspect data first**, and read the last line of an error: `Warning` means continue, `Error` means fix.
- **Pick the tool** by data size, location and goal.

## 7. How to re-run

1. Keep the notebook, CSV and JSON in one folder.
2. Requirements: Python 3.10+, `pandas`, `pyspark`, `pyarrow` (optional), `jupyter`, and **Java 17 or 21**.
3. Choose **Restart and Run All** and confirm there are no errors and the checkpoints match.
4. On Google Colab, uncomment `!pip install pyspark` in the setup cell (Java is already there).

## 8. Submission checklist

- [ ] Notebook renamed `Week12_YourName`
- [ ] Name, ID and program filled in
- [ ] Restart and Run All completes with no errors
- [ ] Part 4 written in your own words
- [ ] Part 5 proposal written for your group
- [ ] Screenshots included
- [ ] Submitted before the end of Week 12
