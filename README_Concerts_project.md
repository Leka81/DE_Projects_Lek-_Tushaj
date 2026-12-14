```markdown
# 🎵 Wavely Live: Concert Tickets Data Pipeline

Welcome to the **Wavely Live** ticketing data pipeline project. This repository contains a production-grade, trustworthy, and idempotent data engineering pipeline built with **PySpark** using a **Medallion (Bronze/Silver/Gold) Architecture**.

## 📌 Project Overview
Wavely has started selling concert tickets in-app. The ticketing partner provides a messy raw data export that requires comprehensive cleaning, processing, deduplication, and quality control before it can be used for reliable business intelligence.

This pipeline is designed to securely ingest, clean, quarantine invalid records, aggregate, and report key business metrics to answer three critical questions from the Live-Events team:
1. **Revenue Performance:** How much revenue did each concert and artist generate so far?
2. **Venue Capacity:** What are the venue occupancy rates (sell-through percentages)?
3. **Purchasing Patterns:** How do sales split by ticket types, and what is the purchase lead time (how early do fans buy tickets)?

---

## 🏗️ Architecture Design

The pipeline organizes data transformation into physical separation layers stored inside `/capstone_lake/concerts/`:

```
 ┌──────────────┐      ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
 │  Raw Sources │ ───> │ Bronze Layer │ ───> │ Silver Layer │ ───> │  Gold Layer  │
 │  (CSV Files) │      │ (Raw Parquet)│      │(Clean/Quaran)│      │(Reporting tables)
 └──────────────┘      └──────────────┘      └──────────────┘      └──────────────┘
```

### 🥉 1. Bronze Layer (`/bronze`)
- **Action:** Ingests raw `.csv` files strictly as `string` schemas to prevent any ingestion loss or parsing failures. 
- **Metadata:** Appends tracking columns `_source_file` and `_ingested_at` for data lineage and auditing.
- **Storage:** Persisted in high-performance columnar **Parquet** format.

### 🥈 2. Silver Layer (`/silver`)
- **Cleaning Rules Applied:**
  - **Null Validation:** Key fields (`sale_id`, `concert_id`, `sold_at`, `quantity`, `price`) must be non-null and correctly parseable; otherwise, records are isolated into the **quarantine table**.
  - **Date/Time Standardizing:** Multi-format timestamps (`yyyy-MM-dd HH:mm:ss`, `dd/MM/yyyy HH:mm`, and `dd.MM.yyyy HH:mm`) are consolidated into a unified UTC `TimestampType`.
  - **Currency Cleaning:** Currency symbols (like `€`), trailing suffixes (like `EUR`), spaces, and European decimal commas are replaced or stripped to safely cast values into strict `DECIMAL(10,2)` (avoiding representation issues of floating-point numbers).
  - **Data Validation:** Quantities and prices must be strictly positive (`> 0`).
  - **Text Normalization:** Ticket types are trimmed and lowercased (`standard`, `standing`, `vip`). Buyer country codes are upper-cased.
  - **Deduplication:** Absolute duplicate rows are dropped based on `sale_id`.
- **Outputs:** 
  - `ticket_sales` (Cleaned, validated, and deduplicated records)
  - `quarantine` (Faulty records kept for debugging and logging)

### 🥇 3. Gold Layer (`/gold`)
Two highly optimized analytical tables are produced for downstream dashboards or querying:
- `concert_revenue`: Computes aggregate tickets sold and exact `revenue_eur` per concert, grouping with artists' information.
- `venue_occupancy`: Merges concert results with venue capacities to calculate real-time `sell_through_pct` (tickets sold / venue capacity * 100).

---

## 🛡️ Pipeline Integrity & Quality Checks

The pipeline implements an **all-or-nothing threshold gate**. If any check fails, the pipeline immediately halts:

1. **Reconciliation Check:** Matches total distinct `sale_id` metrics from the Bronze layer with the combined unique counts in Silver (Clean + Quarantine). No records are lost or dropped silently.
2. **Silver Null Key Check:** Ensures zero primary identifiers (`sale_id`, `concert_id`) contain null values in the clean Silver table.
3. **Sanity Bound Check:** Validates that no concert's sell-through rate exceeds `100%` capacity.

### 🔄 Idempotency
Running the pipeline multiple times sequentially yields the exact same results with no data duplication or drift:
- **Idempotency Status:** `True` (Total calculated revenue remains exact at `906,080.10 EUR` across runs).

---

## 📊 Business Key Findings

### Q1 & Q2: Top Performing Concerts & Venues
- Top ticket-selling concerts include **Dua Lipa** (at Lucerna Music Bar with a **53.0%** sell-through rate) and **Kendrick Lamar** (at Uber Arena).
- **Smaller venues** show much healthier sell-through rates (e.g., Lucerna Music Bar averages ~50% sell-through), whereas **mega-stadiums** (like Olympiastadion with 69,000 capacity) represent huge opportunities for ticket expansion since current sell-through sits below 1%.

### Q3: Ticket Split & Purchasing Speed
- **Standard Tickets** dominate sales with **55.37%** of overall ticket share and generating **415,801.00 EUR**.
- **VIP Tickets** account for only **9.07%** of volume but bring in an outstanding **238,033.80 EUR** (~26.2% of total revenue).
- **Lead Time Insights:** Buying behavior is relatively uniform across ticket types. Customers buy tickets on average **111 to 114 days** prior to the show, indicating a long marketing window is highly beneficial.

---

## 🚀 How to Run

To initialize the PySpark cluster and run the entire pipeline locally or in Google Colab:

```python
# 1. Execute pipeline
run_pipeline()

# 2. View Gold tables 
spark.read.parquet("capstone_lake/concerts/gold/venue_occupancy").show(10)
```

### Technologies Used
- **Apache Spark / PySpark 3.5+**
- **Python 3.10+**
- **Parquet Storage format**
```
