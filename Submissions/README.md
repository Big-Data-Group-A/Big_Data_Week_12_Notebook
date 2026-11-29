# Week 12 Lab: Big Data Tools (SQL, APIs, PySpark)

**Course:** Introduction to Big Data Analytics, AUCA

**Instructor:** Prince Ishimwe

**Student:** IREMBERE OLIVIER

**Student ID:** 28392

**Program:** SENG

**Group:** Group D, 

This repository holds my Week 12 lab: querying data with **SQL**, fetching data from an **API** and reading **JSON**, and scaling analysis with **PySpark**. The lab uses 2,000 mobile-money transactions (November 2026, about 119.9M RWF) and a 24-hour Kigali weather forecast.

---

## Contents

- [Repository structure](#repository-structure)
- [How to run](#how-to-run)
- [Dataset](#dataset)
- [Part 1: SQL with Python](#part-1-sql-with-python)
- [Part 2: APIs and JSON](#part-2-apis-and-json)
- [Part 3: PySpark](#part-3-pyspark)
- [Bonus: Spark speaks SQL](#bonus-spark-speaks-sql)
- [Part 4: Choose your weapon](#part-4-choose-your-weapon)
- [Part 5: Final-project proposal](#part-5-final-project-proposal)
- [Submission checklist](#submission-checklist)

---

## Repository structure

```
.
├── Week12_YourName.ipynb          # completed notebook
├── week12_transactions.csv        # transactions dataset
├── week12_api_sample.json         # offline weather sample
├── momo.db
└── ProjectProposal/
    ├── Group D Project Proposal Road Accident Severity and Risk in Kigali, Rwanda.pdf
├── README.md
└── screenshots/
    ├── ex1_1a.png   ex1_1b.png
    ├── ex1_2a.png   ex1_2b.png
    ├── ex1_3a.png   ex1_3b.png
    ├── ex2_1.png    ex2_2.png    ex2_3.png
    ├── ex3_1.png    ex3_2a.png   ex3_2b.png
    ├── ex3_3a.png   ex3_3b.png   ex3_3c.png
    └── bonus.png
```

## How to run

1. Open `Week12_YourName.ipynb` in Google Colab or Jupyter.
2. Put `week12_transactions.csv` and `week12_api_sample.json` in the same folder as the notebook.
3. In Colab, run the first cell (`!pip install pyspark -q`) and wait 2 to 3 minutes.
4. Run any cell on its own. Each cell has its own imports and loads its own data.

**Requirements:** Python 3, pandas, requests, pyspark (sqlite3 and json are built in).

## Dataset

`week12_transactions.csv` has 2,000 mobile-money transactions.

| Column | Meaning |
|---|---|
| `txn_id` | Transaction ID |
| `date` | Transaction date |
| `hour` | Hour of the day (0 to 23) |
| `district` | District of the transaction |
| `txn_type` | send, receive, paybill or airtime |
| `amount_rwf` | Amount in Rwandan francs |
| `flagged` | 1 if flagged as suspicious, otherwise 0 |

`week12_api_sample.json` is a saved copy of Kigali's 24-hour forecast from Open-Meteo, used when the live API is unavailable.

---

## Part 1: SQL with Python

The CSV is loaded into an SQLite database (`momo.db`, table `transactions`) and queried with `pd.read_sql(query, conn)`.

### Exercise 1.1: SELECT / WHERE / ORDER BY

**(a)** The 5 largest `send` transactions above 100,000 RWF.
**(b)** The number of flagged transactions. Result: **11**.

**Screenshot 1.1(a)**

![Exercise 1.1a](screenshots/Exercise1.1(a).png)

**Screenshot 1.1(b)**

![Exercise 1.1b](screenshots/Exercise1.1(b).png)

### Exercise 1.2: GROUP BY

**(a)** Count, sum and average per `txn_type`, ordered by total. **`send` moves the most, about 62.0M RWF.**
**(b)** Total per district. **Muhanga leads with about 21.1M RWF.**

**Screenshot 1.2(a)**

![Exercise 1.2a](screenshots/Exercise1.2(a).png)

**Screenshot 1.2(b)**

![Exercise 1.2b](screenshots/Exercise1.2(b).png)

### Exercise 1.3: The busiest hour

**(a)** Transactions per hour in SQL.
**(b)** The same answer in Pandas, confirming both agree. **Hour 20 is busiest, with 185 transactions.**

**Screenshot 1.3(a)**

![Exercise 1.3a](screenshots/Exercise1.3(a).png)

**Screenshot 1.3(b)**

![Exercise 1.3b](screenshots/Exercise1.3(b).png)

---

## Part 2: APIs and JSON

### Exercise 2.1: JSON by hand

Parse a JSON string with `json.loads` and print the city, the number of readings and their average (2 decimals).

**Screenshot 2.1**

![Exercise 2.1](screenshots/Exercise2.1.png)

### Exercise 2.2: Call a real API

Fetch Kigali's 24-hour forecast from Open-Meteo, with a fallback to `week12_api_sample.json` when offline. Print the number of hours, the max and min temperature, and the time of the hottest hour.

| Item | Result (sample file) |
|---|---|
| Hours | 24 |
| Max temperature | 27.9 °C |
| Min temperature | 15.9 °C |
| Hottest hour | 2026-11-22T14:00 |

Live results may differ from the sample file.

**Screenshot 2.2**

![Exercise 2.2](screenshots/Exercise2.2.png)

### Exercise 2.3: API data meets your toolbox

Build a DataFrame with `time` and `temp_c`, run `describe()`, and count hours at or above 25 °C with a mask (sample file result: **7**).

**Screenshot 2.3**

![Exercise 2.3](screenshots/Exercise2.3.png)

---

## Part 3: PySpark

### Exercise 3.1: Load and inspect

Load the CSV into a Spark DataFrame `sdf` with `header=True, inferSchema=True`. Print the row count (**2000**), the schema and the first 5 rows.

**Screenshot 3.1**

![Exercise 3.1](screenshots/Exercise3.1.png)

### Exercise 3.2: Filter

**(a)** Transactions above 100,000 RWF. Result: **451**.
**(b)** Five flagged transactions.

**Screenshot 3.2(a)**

![Exercise 3.2a](screenshots/Exercise3.2(a).png)

**Screenshot 3.2(b)**

![Exercise 3.2b](screenshots/Exercise3.2(b).png)

### Exercise 3.3: groupBy

**(a)** Total amount per `txn_type`.
**(b)** Per-district totals converted with `.toPandas()` and sorted.
**(c)** The Spark answers match the SQL answers: `send` about 62.0M RWF and Muhanga about 21.1M RWF.

**Screenshot 3.3(a)**

![Exercise 3.3a](screenshots/Exercise3.3(a).png)

**Screenshot 3.3(b)**

![Exercise 3.3b](screenshots/Exercise3.3(b).png)

**Screenshot 3.3(c)**

![Exercise 3.3c](screenshots/Exercise3.3(c).png)

---

## Bonus: Spark speaks SQL

The view is registered with `sdf.createOrReplaceTempView("transactions")` and the Part 1 `GROUP BY` runs unchanged through `spark.sql(...)`.

**Why it matters:** the same SQL runs on SQLite and on a cluster of thousands of machines. You learn one language and reuse it at any scale, with no rewriting as data grows.

**Screenshot Bonus**

![Bonus](screenshots/Bonus(+3)—SparkspeaksSQLtoo.png)

---

## Part 4: Choose your weapon

| Scenario | First tool | Why |
|---|---|---|
| Ministry of Health PostgreSQL database, monthly totals per district | **SQL** | The data already lives in the database, so GROUP BY runs next to the data and returns a small result. |
| 40,000-row CSV needing cleaning, three charts and a regression model | **Pandas** | It fits in memory and works with charting and modelling libraries. |
| Nationwide call records, 40 TB on a cluster | **Spark** | The data is too large for one machine, and Spark processes it in parallel where it sits. |
| Dashboard that always shows today's weather without uploads | **API** | Only an API delivers fresh data on demand. |

---

## Part 5: Final-project proposal

**Group D: Road Accident Severity and Risk in Kigali, Rwanda** (Public Safety)

- **Question:** What patterns (time, day, road conditions, vehicle type, location) are associated with road crashes in Kigali, and can police data predict whether a crash will be grievous or fatal?
- **Dataset:** Kigali Traffic Police crash records for 2013, published openly on figshare (DOI 10.6084/m9.figshare.2058630) by Patel et al., BMC Public Health 2016, under CC BY 4.0 and de-identified. The paper reports 2,589 crashes (minimum required: 500).
- **Why it matters:** Road crashes threaten public safety. Knowing when, where and under which conditions serious crashes happen helps police and city authorities target enforcement and prevention.
- **Planned model:** Classification of crash severity (grievous or fatal versus non-grievous), comparing Logistic Regression, Decision Tree and Random Forest. It will be evaluated with a confusion matrix, precision, recall and F1-score, and presented in an interactive Plotly HTML dashboard.

---

## Submission checklist

- [x] Notebook renamed `Week12_YourName`
- [x] SQL and Spark answers agree
- [x] API exercise ran (live or offline)
- [x] Part 4 scenarios answered
- [x] Project proposal written
- [ ] Screenshots added to the `screenshots/` folder
- [ ] Submitted before the end of Week 12
