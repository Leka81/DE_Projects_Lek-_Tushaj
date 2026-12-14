 ```markdown
# Wavely Podcasts: Data Engineering Pipeline

Welcome to the **Wavely Podcasts Analytics Pipeline**! This repository hosts a robust, end-to-end ELT data pipeline built in PySpark that processes podcast streaming engagement data. The pipeline extracts raw listener records, cleans and deduplicates them using a medallion architecture (Bronze $\rightarrow$ Silver $\rightarrow$ Gold), runs strictly defined quality assurance tests, and aggregates key business metrics.

## 📋 Project Goals & Business Questions
Our content team wanted answers to three key product questions:
1. **Show Engagement:** Which podcast shows accumulate the highest total listening hours?
2. **Category Completion:** Which content categories do users finish? (*Completion Rate = Seconds Listened / Episode Duration*)
3. **Trend Development:** How does listening behavior evolve day-by-day across different device types?

---

## 🏗️ Medallion Architecture

```
  [ Raw CSV Logs ]
         │
         ▼
┌─────────────────┐
│  Bronze Layer   │ ──► Casts raw lines as strings, appends file metadata
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Silver Layer   │ ──► Parser, Schema casting & Deduplication
└─────────────────┘
         │  └─► [ Quarantine Table ] ──► (Saves null IDs, corrupted times, negative durations)
         ▼
┌─────────────────┐
│   Gold Layer    │ ──► Business-level aggregations (Aggregated metrics per Show, Category, Day)
└─────────────────┘
```

### 1. Bronze (Raw Raw Data)
- Loads raw comma-separated tracking files as clean single-column string rows.
- Appends metadata tracking columns: `_source_file` and `_ingested_at` for total data lineage.
- Eliminates raw redundant headers from wildcard loading.

### 2. Silver (Validated & Cleaned)
- Splits unstructured Bronze text values into strictly typed schemas.
- **Quarantine Criteria:** To guarantee downstream trustworthiness, rows are automatically routed to a **Quarantine table** if they meet any of the following rules:
  - `listen_id`, `listened_at`, or `episode_id` is missing (`NULL`).
  - `seconds_listened` is `NULL` or negative (corrupted client pings).
- **Deduplication:** Dropped duplicate event entries on `listen_id` to ensure unique metrics.

### 3. Gold (Business Aggregations)
- Joins cleaned Silver telemetry with dimensions table datasets (`shows` and `episodes`).
- Computes capped completion percentages (capped at 100% max per track) and calculates totals in hours.

---

## 📈 Key Insights & Answers

### Q1: Top Shows by Listening Hours
Our users spent the most absolute time tuning into **Startup Stories** and **Vienna Calling**.

| Rank | Show Name | Total Listening Hours |
| :---: | :--- | :---: |
| 1 | Startup Stories | 569.91 hrs |
| 2 | Vienna Calling | 535.62 hrs |
| 3 | Data Bytes | 504.65 hrs |
| 4 | Crime Files | 414.13 hrs |

### Q2: Category Completion Rates
While tech shows get high total hours, **Sports** and **News** have the most dedicated listeners who complete more of the episodes.

| Category | Average Completion Rate |
| :--- | :---: |
| **Sports** | 52.02% |
| **News** | 51.39% |
| **Music** | 51.13% |
| **True Crime**| 51.12% |

### Q3: Listening Patterns by Device and Day
* **Mobile** is the undisputed dominant device type, capturing roughly **70-75%** of daily streams.
* Listening remains relatively steady across weekdays, showing healthy engagement peaks during mid-week commutes.

---

## 🧪 Pipeline Quality Gates
We enforced a **fail-fast** standard. Before any run updates Gold, it must clear three distinct checks:

1. **Uniqueness Gate:** Verifies that no duplicate `listen_id` values exist in the Silver directory.
2. **Integrity Gate:** Confirms zero null fields remain in primary keys.
3. **Reconciliation Check:** Validates that incoming raw bronze rows precisely equal processed silver rows plus quarantined records, ensuring zero data loss during operations.
```
