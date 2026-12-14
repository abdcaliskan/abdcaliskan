# Hi, I'm Abdullah Caliskan

**Data Engineer** based in Munich, Germany (M.Sc. Management & Digital Technology @ TUM · B.Sc. Management Engineering @ ITU).  
I build cloud ETL/ELT pipelines, warehouse data models, and analytics platforms with **SQL, Python, PySpark, and TypeScript**.

---

### Core Stack
- **Warehouse & Modeling:** Snowflake, BigQuery, Databricks (PySpark / SQL), dbt, DuckDB, LookML
- **Pipelines & Services:** Python, TypeScript (Node.js), Apache Airflow, Azure Data Factory (ADF), Docker, GitHub Actions
- **AI-Native Engineering:** Google Antigravity, Cursor, GitHub Copilot — paired with automated SQL cost guards, unit tests, and reconciliation gates

---

### Featured Project

#### [`pulse-mobile-data-platform`](https://github.com/abdcaliskan/pulse-mobile-data-platform)
End-to-end multi-app mobile analytics & marketing attribution platform modeled on modern consumer-AI app data stacks:
- **TypeScript Event Router (`services/event-router`):** Schema validation (`zod`), bounded TTL deduplication, 7-day click / 24-hour view attribution matching, Apple/Google IAP receipt state machine with refund net-revenue reversal, and Dead-Letter Queue.
- **Python ETL + Airflow + DuckDB ELT (`pipelines`):** Multi-channel marketing ad-spend extractors (Meta, TikTok, Google Ads) with exponential backoff retries, dirty synthetic event generator (~4% duplicates, ~3% late-arriving offline events, ~5% refunds), partition-idempotent DuckDB marts, and automated revenue reconciliation.
- **BigQuery dbt + LookML (`warehouse/dbt`, `lookml`):** `insert_overwrite` incremental models with 3-day late-arrival lookback, `PARTITION BY` + `CLUSTER BY` + `require_partition_filter`, gap-and-islands sessionization, D1/D7/D30 cohort retention, trial-to-paid funnel, ROAS/LTV, and LookML PDTs/datagroups.
- **AI-Native Guardrails (`AGENTS.md`, `scripts/bq_cost_guard.py`):** Automated CI SQL cost guard + BigQuery `dry_run` byte estimator + 30M-row BigQuery Sandbox partition/cluster benchmark + audit log.

---

### Experience Snapshot
- **E.ON Energy Markets GmbH** — Data Engineering & Trading Analytics *(Munich)*: Automated Dev/QA/Prod ETL/ELT pipelines (Azure Data Factory, Azure Data Lake, Snowflake, Databricks PySpark/SQL), BESS telemetry monitoring, P&L reporting.
- **AssetMetrix** — Reporting Engineer *(Munich)*: Complex SQL optimization, source-to-target validation, Cursor + Git reporting workflows.
- **Ford Motor Company** — BI & Data Reporting Specialist *(Istanbul)*: Operational KPI reporting & SAP/BI workflow automation.
- **Robust Ventures** — Data & Operations Automation Specialist *(Istanbul)*: Modular Python + SQL + Streamlit planning app across 10 Amazon markets.

---

### Connect
- **LinkedIn:** [linkedin.com/in/abdullahcaliskann](https://www.linkedin.com/in/abdullahcaliskann)
- **Email:** [abdullahcaliskannn@gmail.com](mailto:abdullahcaliskannn@gmail.com)
