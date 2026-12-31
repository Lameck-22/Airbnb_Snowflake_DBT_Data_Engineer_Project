# Airbnb End-to-End Data Engineering Pipeline (AWS S3, Snowflake & dbt)

An end-to-end data engineering project that ingests raw Airbnb datasets from **Amazon S3** into a **Snowflake** staging layer and transforms them into an analytics-ready **Medallion Architecture** (Bronze, Silver, Gold) using **dbt Core**.

---

##  Architecture
<img width="1344" height="756" alt="image_4988f472" src="https://github.com/user-attachments/assets/5d724327-0025-455f-ab62-89dcd79c094d" />

### Data Flow Overview
1. **Data Lake (Amazon S3):** Stores raw Airbnb source files (CSV/Parquet).
2. **Ingestion & Staging (Snowflake):** Connects to S3 via an External Stage and loads raw files into Snowflake staging tables using `COPY INTO`.
3. **Transformation (dbt Core):**
   Bronze Layer: Raw ingestion and incremental models preserving source fidelity from staging.
   Silver Layer: Data cleaning, deduplication, type standardization, and entity joins.
   Gold Layer: Business-level aggregations, dimensional models, and reporting marts.
4. **Data Quality & Governance:** Automated dbt schema/custom tests, SCD Type 2 snapshots, and auto-generated lineage documentation.

---

##  Tech Stack

* **Cloud Storage:** Amazon S3
* **Cloud Data Warehouse:** Snowflake
* **Data Transformation:** dbt Core (`dbt-snowflake`)
* **Languages:** SQL, Jinja, Python

---

## Repository Structure

```text
Airbnb_Snowflake_DBT_Data_Engineer_Project/
├── aws_dbt_snowflake_proj/      # Main dbt project directory
│   ├── analyses/                # Ad-hoc analytical SQL queries
│   ├── macros/                  # Reusable Jinja macros
│   ├── models/                  # Medallion transformation models
│   │   ├── bronze/              # Raw ingestion & incremental models
│   │   ├── silver/              # Cleaned, standardized & joined models
│   │   └── gold/                # Business aggregates & marts
│   ├── seeds/                   # Static lookup CSV files
│   ├── snapshots/               # SCD Type 2 historical tracking
│   ├── tests/                   # Custom data quality tests
│   └── dbt_project.yml          # dbt project configuration
├── logs/                        # dbt execution logs
├── profiles.yml                 # Snowflake connection profile template
├── requirements.txt             # Python & dbt dependencies
└── README.md                    # Project documentation
```

## Getting Started

### 1. Prerequisites
* Python 3.9+
* A **Snowflake** account with appropriate roles, warehouse, database, and schemas configured
* An **AWS S3** bucket containing the raw Airbnb files and a Snowflake Storage Integration / External Stage

### 2. Clone the Repository
```bash
git clone https://github.com
cd Airbnb_Snowflake_DBT_Data_Engineer_Project
```
### 3. Set Up Virtual Environment & Install Dependencies
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```
### 4. Configure Snowflake Connection

Update `profiles.yml` (or copy it to `~/.dbt/profiles.yml`) with your Snowflake credentials:

```yaml
aws_dbt_snowflake_proj:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: <your_snowflake_account>
      user: <your_username>
      password: <your_password>
      role: <your_role>
      database: <your_database>
      warehouse: <your_warehouse>
      schema: <default_schema>
      threads: 4
```
### 5. Run the dbt Pipeline

Navigate into the dbt project folder and execute the pipeline:

```bash
cd aws_dbt_snowflake_proj

# Verify database connection
dbt debug

# Run snapshots (SCD Type 2)
dbt snapshot

# Build Bronze, Silver, and Gold models
dbt run

# Run data quality tests
dbt test

# Generate and serve documentation
dbt docs generate
dbt docs serve
```
### Sample Snowflake Query
<img width="1366" height="646" alt="Screenshot (72)" src="https://github.com/user-attachments/assets/8844ebd8-2c95-498e-8359-c13da32094d0" />

### DBT Core Screenshots
<img width="1366" height="768" alt="Screenshot (70)" src="https://github.com/user-attachments/assets/f86c2562-5ac8-415f-9546-5e9b8458de3b" />

**Lineage in DBT**
<img width="1366" height="768" alt="Screenshot (69)" src="https://github.com/user-attachments/assets/8a8c5071-7e41-4daa-a591-27e82040bc2a" />
