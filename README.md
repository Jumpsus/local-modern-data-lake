# 🚀 Local Modern Data Lake Sandbox (MinIO + DuckDB + Grafana)

Build and run an enterprise-grade, lightning-fast Modern Data Lake architecture right on your local machine—fully offline inside Docker in under 15 minutes! No internet connection or surprise cloud bills required.

---

## 🏗️ Architecture Stack

* **Storage (Object Storage):** **MinIO** — Your local Amazon S3-compatible object storage. This acts as the repository for raw partitioned Parquet files.
* **Query Engine:** **DuckDB** (via MotherDuck Plugin) — The SQL Swiss Army knife of data analytics. It queries Parquet files inside MinIO instantly with zero infrastructure overhead.
* **Data Visualization:** **Grafana** — The industry-standard analytics dashboard that transforms pure SQL queries into beautiful interactive graphs.

---

## 📂 Project Directory Structure

Ensure your project directory looks exactly like this before spinning up the containers:

```text
local-data-lake-sandbox/
├── docker-compose.yml
├── README.md
└── plugins/
    └── motherduck-duckdb-datasource/   <-- Extract the downloaded Grafana plugin zip here
