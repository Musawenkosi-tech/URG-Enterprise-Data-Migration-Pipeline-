# URG-Enterprise-Data-Migration

**Migrating four messy legacy retail exports into a trusted Bronze → Silver → Gold Delta Lake, with every single row accounted for.**

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=for-the-badge&logo=delta&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

> Capstone project for the **Witle Academy Data Engineering Bootcamp**. The project brief and the legacy source data were provided by Witle Academy.

---

## 🎯 At a glance

| Dataset | Source rows | Migrated to Gold | Quarantined | Duplicates removed |
|---|---|---|---|---|
| Customers | 5,140 | 5,000 | 0 | 140 |
| Orders | 15,220 | 14,398 | 602 | 220 |
| Transactions | 18,250 | 16,708 | 1,292 | 250 |
| Products | 2,070 | 2,000 | 0 | 70 |
| **Total** | **40,680** | **38,106** | **1,894** | **680** |

**Reconciliation:** `source rows = gold rows + quarantined rows + duplicates removed` holds for all four datasets ✅, checked separately for each dataset so an error in one table can't hide behind another.

---

## 📖 The problem

Ubuntu Retail Group (the company in the project brief) is retiring its legacy ERP, System A, and moving to a modern analytics platform, System B. Four exports (customers, orders, transactions, products) carry the usual real-world damage: duplicate records, inconsistent date and currency formats, numeric IDs stored as text, mixed-case categories, and orphaned records that point at parents that don't exist.

**The challenge isn't moving the data. It's proving nothing was lost or silently changed on the way.**

---

## 🧭 Architecture

```mermaid
flowchart LR
    A[Legacy CSVs<br/>Unity Catalog Volume] --> B[🥉 Bronze<br/>raw, as received<br/>+ ingestion metadata]
    B --> C[🥈 Silver<br/>cleaned and standardised]
    C --> D[🥇 Gold<br/>conformed target model]
    C --> Q[(⚠️ bad_records<br/>quarantine + reason)]
    D --> V[✔️ Validation<br/>SQL checks + reconciliation]
```

| Layer | What it does | Why |
|---|---|---|
| 🥉 **Bronze** | Loads files exactly as received (all columns as text) and adds `ingested_at`, `source_file` and `batch_id` | A faithful copy means any later cleaning bug can be fixed without re-fetching the source |
| 🥈 **Silver** | Standardises text, fixes types and formats, removes duplicates, enforces referential integrity | Cleaning rules change often, so they live apart from ingestion |
| ⚠️ **Quarantine** | Rows that can't be safely fixed go to `bad_records` with `source_file`, `rejection_reason`, `rejected_at` and the original `raw_record` | Nothing is dropped silently, and every rejection is explainable |
| 🥇 **Gold** | Four target tables (customers, orders, transactions, products) with explicit data types | Consumers get one trusted, consistent model |
| ✔️ **Validation** | SQL checks on row counts, key uniqueness, nulls and orphans | Evidence that the migration is correct |

---

## 🔍 Data quality issues found and how each was handled

| Issue | Decision | Rows affected (source) | Why |
|---|---|---|---|
| Duplicate records | Keep one row per cleaned ID, after an assert confirms the copies hold the same information | 680 removed | Removes only true copies, and stops the pipeline if two rows with one ID disagree |
| Mixed date formats | Parse each format explicitly (`dd/MM/yyyy`, `MM-dd-yyyy`, `yyyy-MM-dd`) | Three formats across customers, orders and transactions; all parsed | Spark must be told the format, or day and month can be read the wrong way round |
| Currency symbols and decimal commas | Remove the `R` prefix, swap the decimal comma for a point, cast to `decimal(12,2)` | Amounts in orders, transactions and both product prices | Money needs exact decimals, so no floating-point rounding |
| Numeric IDs stored as text, some with a letter prefix | Trim, strip the prefix, cast to integer | 177 customers, 298 orders, 296 transactions, 65 products | One clean key is needed to match tables and find duplicates |
| Inconsistent categories, statuses and flags | Standardise to one spelling each; flags become booleans; unmapped status becomes `Unknown` (checked by an assert) and unmapped payment method becomes null | Account type in 9 spellings of 3 values; flags in 6 spellings | A single controlled set makes grouping and reporting reliable |
| Orphaned records | Quarantine with a reason code | 602 orders and 1,292 transactions | Gold must hold only keys that point to real records, and quarantine keeps the evidence |
| Null values | Keep as null, don't delete the row | 361 order amounts and 274 transaction amounts in gold | A real business record with one blank field is still worth keeping |
| Retail price below cost | Flag with `price_below_cost`, don't change | 60 products | Only the business can say whether it's a promotion or a mistake |

---

## 💡 Design decisions worth a look

- **Bronze is all text.** Letting Spark guess types would silently turn bad values into nulls and destroy the evidence silver needs.
- **Quarantine instead of delete.** Every rejected row keeps its original record and a reason code (`MISSING_CUSTOMER`, `ORPHAN_CUSTOMER`, `MISSING_ORDER_ID`, `ORPHAN_ORDER`).
- **Order of cleaning matters.** Standardise text, cast types, deduplicate, then check cross-table integrity. Transactions are checked against the *valid* orders only, so a transaction whose order was rejected is rejected too.
- **Anti and semi joins for integrity.** `left_anti` finds the rows with no match, and `left_semi` keeps the rows that have one, without adding columns or duplicating rows.
- **Re-runnable notebooks.** Each write uses `overwrite`, so running a notebook again replaces its tables instead of duplicating rows.
- **Validation in SQL, setup in PySpark.** A different language from the one that built the data lowers the risk of the same mistake hiding in both.

---

## ✅ Validation

All four checks ran in SQL against the gold tables and passed:

| Check | Result |
|---|---|
| Row count reconciliation (source, bronze, gold) | PASS for all four datasets |
| Duplicate keys | 0 in every table |
| Nulls in key columns | 0 in every table |
| Orphaned foreign keys | 0 (orders to customers, orders to products, transactions to orders) |

---

## 🗂️ Repository structure

```
├── notebooks/
│   ├── Data Exploration.ipynb        # data profiling, findings logged
│   ├── Bronze Ingestion.ipynb        # raw ingestion + metadata
│   ├── Silver Transformation.ipynb   # cleaning, dedup, integrity, quarantine
│   ├── Gold Transformation.ipynb     # target model
│   └── Validation.ipynb              # checks + reconciliation
├── docs/
│   ├── source_to_target_mapping.xlsx
│   ├── data_quality_report.docs
│   
└── README.md
```

> The raw data files are not included in this repository.

---

## ▶️ How to run

1. Upload the four source CSVs to a Unity Catalog volume.
2. Set `catalog`, `schema` and `volume` in the config cell of each notebook.
3. Run the notebooks in order: Bronze → Silver → Gold → Validation. Run each notebook from top to bottom, so no cell works on stale data.

---

## 🧠 What I learned

- **Prove it, don't assume it.** A pipeline that finishes without errors can still lose rows. Reconciling every dataset against the source was the only way to know nothing had gone missing.
- **Silent failures are the dangerous ones.** A misspelled column name passed to `drop()` does nothing and raises no error, and `COALESCE` can turn a join that matched nothing into a harmless-looking zero. Reading the numbers, not just watching for red errors, is what caught both.
- **Spark is lazy and DataFrames are immutable.** Re-running a cell on an already-changed DataFrame gave confusing results until I reloaded from the Bronze table and ran everything in order.
- **Document the why.** Writing the mapping and the decisions down forced me to explain every choice, which is how I found the gaps in my own understanding.

---

## 👤 Author

**Musawenkosi Mhlambi**, IT student and data engineering bootcamp learner

[GitHub](https://github.com/Musawenkosi-tech) · [LinkedIn](https://linkedin.com/in/musawenkosi-mhlambi-04b5ba310)

---

## 🙏 Acknowledgements

Built as the capstone project of the **Witle Academy Data Engineering Bootcamp**. Thank you to Witle Academy and the bootcamp facilitators for the project brief, the legacy dataset, and the training in Python, SQL, Spark and Databricks that made this project possible. 
