# Part 4 · Choose Your Weapon (3 marks)

For each scenario, choose the tool and give the reason.

**1. The data already lives in a PostgreSQL database and you need totals by month and district.**
**Tool: SQL.**
The data is already in a database, so a `GROUP BY month, district` query runs where the data lives. Nothing needs copying or exporting, and the database engine is built for this kind of aggregation.

**2. A 40,000-row CSV needs charts and a regression.**
**Tool: Pandas.**
40,000 rows fit easily in a laptop's memory. Pandas works directly with Matplotlib/Seaborn for charts and scikit-learn for regression. Spark would add overhead with no benefit at this size.

**3. A 40 TB dataset sits on a cluster.**
**Tool: Spark (PySpark).**
40 TB is far beyond the memory and disk of one machine. Spark splits the data across the cluster's nodes, processes the pieces in parallel, and combines the results.

**4. A dashboard must show fresh weather data on every refresh.**
**Tool: API.**
Only a live API (for example Open-Meteo) can return up-to-date data each time without anyone uploading a new file. The dashboard sends a request and parses the JSON response.

---

# Part 5 · Final-Project Proposal

**Project title:** Detecting Suspicious Mobile-Money Transactions in Rwanda

**1. Question**
Which factors (hour of day, district, transaction type and amount) best predict whether a mobile-money transaction in Rwanda is flagged as suspicious?

**2. Dataset**
A mobile-money transaction dataset with the same structure as the Week 12 data (`txn_id`, `date`, `hour`, `district`, `txn_type`, `amount_rwf`, `flagged`). The Week 12 file has 2,000 rows, so it already clears the 500-row minimum. We will extend it with additional months or a public financial-inclusion dataset to give more flagged cases to learn from.

**3. Why it matters**
Early detection of suspicious transactions protects customers from fraud and supports trust in Rwanda's digital-finance system. It also helps providers focus limited review time on the transactions that matter most.

**4. What the Week 12 data already shows**
- Only 11 of 2,000 transactions (0.55%) are flagged, so the classes are heavily imbalanced.
- All 11 flagged transactions are `send` type, with amounts of 127,000–134,000 RWF. The average flagged amount is about 128,900 RWF, against about 59,600 RWF for unflagged ones.
- The flagged rows come from many hours and districts, so amount and type look more informative than location.

**5. Planned model**
Classification, because the target (`flagged`: 0 or 1) is categorical. We will start with logistic regression as an interpretable baseline, then try a random forest. Because flagged cases are so rare, we will:
- use class weights (or resampling) to handle the imbalance;
- split the data in a stratified way so both sets contain flagged cases;
- judge the models by precision, recall and F1 rather than accuracy. A model that predicts "not flagged" every time would score 99.45% accuracy and catch nothing.

**6. Tools**
SQL for extraction and aggregation, Pandas for cleaning and features, scikit-learn for modelling, and PySpark if the extended dataset grows too large for one machine.

**7. Limitation to state**
With only 11 flagged cases, results will be unstable, so we will say so and collect more data before drawing strong conclusions.
