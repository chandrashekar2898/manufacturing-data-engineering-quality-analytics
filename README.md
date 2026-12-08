# Manufacturing Production & Quality Analytics: End-to-End Data Engineering Pipeline with Medallion Architecture

An end-to-end manufacturing data engineering and analytics pipeline built using **Azure Databricks**, **Python/PySpark**, **Delta Lake**, **Lakeflow Spark Declarative Pipelines (SDP)**, and **Medallion Architecture (Bronze → Silver → Gold)**.

The project processes four manufacturing source CSV files covering machine information, production activities, quality inspections, and machine downtime. It preserves raw records in Bronze, standardizes and validates data in Silver, separates valid and rejected records, and prepares business-ready manufacturing analytics in Gold.

The solution also includes Databricks Workflows for orchestration and a Databricks AI/BI Dashboard for manufacturing performance reporting.
<img width="2176" height="1882" alt="architecture png" src="https://github.com/user-attachments/assets/bb3c2116-4aea-4ece-9443-48ebdc9ec074" />


---

## Table of Contents

1. [Business Problem](#business-problem)
2. [Architecture](#architecture)
3. [Pipeline Lineage](#pipeline-lineage)
4. [Tech Stack](#tech-stack)
5. [Dataset](#dataset)
6. [Repository Structure](#repository-structure)
7. [Layer Details](#layer-details)
8. [Data Quality Rules](#data-quality-rules)
9. [Reconciliation](#reconciliation)
10. [How to Run](#how-to-run)
11. [Business Requirements Coverage](#business-requirements-coverage)
12. [Key Learnings](#key-learnings)
13. [Future Improvements](#future-improvements)

---

## Business Problem

A manufacturing company operates multiple factories and production lines. It collects operational information in separate CSV files covering machines, production activities, quality inspections, and machine downtime.

Combining these files manually makes it difficult to monitor production output, compare actual production with ideal capacity, evaluate machine performance, identify product defects, and understand downtime.

Source data may also contain missing identifiers, duplicate records, inconsistent text formatting, invalid dates and timestamps, incorrect production quantities, and inconsistent quality measurements.

Using such data directly for reporting can produce unreliable manufacturing metrics.

The objective of this project is to build a scalable and repeatable data engineering pipeline that ingests, cleans, validates, transforms, and aggregates manufacturing data to support data-driven operational decisions.

## Architecture

### Medallion Architecture

| Layer  | Main object                            | Description                                           |
| ------ | -------------------------------------- | ----------------------------------------------------- |
| Bronze | `bronze_machines`                      | Raw machine records ingested through Auto Loader      |
| Bronze | `bronze_production`                    | Raw production activity records                       |
| Bronze | `bronze_quality_inspections`           | Raw quality inspection records                        |
| Bronze | `bronze_machine_downtime`              | Raw machine downtime records                          |
| Silver | `silver_machines_validated`            | Machine records with validation status and reasons    |
| Silver | `silver_machines`                      | Validated machine records                             |
| Silver | `silver_machines_rejected`             | Rejected machine records with rejection reasons       |
| Silver | `silver_production_validated`          | Production records with validation status and reasons |
| Silver | `silver_production`                    | Validated production records                          |
| Silver | `silver_production_rejected`           | Rejected production records with rejection reasons    |
| Silver | `silver_quality_inspections_validated` | Inspection records with validation status and reasons |
| Silver | `silver_quality_inspections`           | Validated quality inspection records                  |
| Silver | `silver_quality_inspections_rejected`  | Rejected inspection records with rejection reasons    |
| Silver | `silver_machine_downtime_validated`    | Downtime records with validation status and reasons   |
| Silver | `silver_machine_downtime`              | Validated machine downtime records                    |
| Silver | `silver_machine_downtime_rejected`     | Rejected downtime records with rejection reasons      |
| Gold   | `gold_daily_production`                | Daily production and factory-wise analysis            |
| Gold   | `gold_machine_performance`             | Machine-level production and performance analysis     |
| Gold   | `gold_quality_analysis`                | Product quality and defect analysis                   |
| Gold   | `gold_downtime_analysis`               | Machine downtime and downtime-reason analysis         |

### Pipeline Lineage

   <img width="2496" height="1652" alt="pipeline_lineage png" src="https://github.com/user-attachments/assets/e5973a29-2d93-4207-81da-a879bc67d662" />

```

### Pipeline Components

| Object                       | Type                  | Description                                |
| ---------------------------- | --------------------- | ------------------------------------------ |
| `bronze_machines`            | Streaming table       | Raw machine data ingestion                 |
| `bronze_production`          | Streaming table       | Raw production data ingestion              |
| `bronze_quality_inspections` | Streaming table       | Raw quality inspection data ingestion      |
| `bronze_machine_downtime`    | Streaming table       | Raw machine downtime data ingestion        |
| Silver validated datasets    | Intermediate datasets | Data standardization and validation        |
| Silver valid datasets        | Silver outputs        | Trusted records for downstream processing  |
| Silver rejected datasets     | Silver outputs        | Invalid records with rejection reasons     |
| `gold_daily_production`      | Gold output           | Daily production analytics                 |
| `gold_machine_performance`   | Gold output           | Machine performance analytics              |
| `gold_quality_analysis`      | Gold output           | Quality and defect analytics               |
| `gold_downtime_analysis`     | Gold output           | Downtime analytics                         |
| Lakeflow SDP                 | Pipeline              | Declarative data processing                |
| Databricks Workflows         | Orchestration         | Pipeline execution and workflow management |
| AI/BI Dashboard              | Reporting             | Manufacturing analytics and visualization  |

---

## Tech Stack

| Technology                                 | Used for                                                    |
| ------------------------------------------ | ----------------------------------------------------------- |
| Azure Databricks                           | Development and execution platform                          |
| Lakeflow Spark Declarative Pipelines (SDP) | Declarative pipeline definitions and managed execution      |
| Python / PySpark                           | Data ingestion, transformation, validation, and aggregation |
| Auto Loader (`cloudFiles`)                 | Incremental discovery and ingestion of CSV files            |
| Unity Catalog Volumes                      | Landing location for source CSV files                       |
| Delta Lake                                 | Storage for Bronze, Silver, and Gold datasets               |
| Databricks Workflows                       | Pipeline orchestration                                      |
| Databricks Notebooks                       | Data profiling, validation, and inspection                  |
| Databricks AI/BI Dashboard                 | Manufacturing analytics and reporting                       |

---

## Dataset

**Dataset:** Manufacturing Production & Quality Dataset

The project uses four source CSV files.

| File name                 | Description                                  |
| ------------------------- | -------------------------------------------- |
| `machines.csv`            | Machine master information                   |
| `production.csv`          | Production activity and output information   |
| `quality_inspections.csv` | Product quality inspection records           |
| `machine_downtime.csv`    | Machine downtime and maintenance information |

### Dataset Relationships

- `machines.machine_id` → `production.machine_id`
- `production.production_id` → `quality_inspections.production_id`
- `production.production_id` → `machine_downtime.production_id`
- `machines.machine_id` → `machine_downtime.machine_id`

These relationships connect machine information with production activities, quality inspections, and downtime records.

### Databricks Source Configuration

| Configuration        | Value                                                  |
| -------------------- | ------------------------------------------------------ |
| Catalog              | `manufacturing`                                        |
| Target schema        | `default`                                              |
| Source Volume schema | `manufacturing_schema`                                 |
| Volume               | `landing`                                              |
| Landing path         | `/Volumes/manufacturing/manufacturing_schema/landing/` |

The four CSV files are stored in a Unity Catalog Volume and ingested through Auto Loader.

**Source row counts:** To be populated using the actual source profiling and pipeline execution results.

---

## Repository Structure

Suggested GitHub repository structure:

```text
manufacturing-production-quality-analytics/
│
├── README.md
│
├── data/
│   ├── machines.csv
│   ├── production.csv
│   ├── quality_inspections.csv
│   └── machine_downtime.csv
│
├── pipeline/
│   └── manufacturing_pipeline.py
│
├── notebooks/
│   ├── source_data_profiling
│   └── manufacturing_validation
│
├── docs/
│   ├── data_quality_rules.md
│   ├── reconciliation.md
│   └── project_review_questions_answers.md
│
├── validation/
│   └── reconciliation_checks.sql
│
└── images/
    ├── architecture.png
    ├── pipeline_lineage.png
    └── dashboard/
```

---

## Layer Details

### 1. Bronze Layer — Raw Ingestion

**Source folder:** `/Volumes/manufacturing/manufacturing_schema/landing/`

**Configured catalog/schema:** `manufacturing.default`

The Bronze layer ingests the four manufacturing CSV files using Auto Loader (`cloudFiles`).

| Source file               | Bronze table                 |
| ------------------------- | ---------------------------- |
| `machines.csv`            | `bronze_machines`            |
| `production.csv`          | `bronze_production`          |
| `quality_inspections.csv` | `bronze_quality_inspections` |
| `machine_downtime.csv`    | `bronze_machine_downtime`    |

Bronze processing:

- Reads incoming CSV files using Auto Loader.
- Preserves the original source values.
- Stores source columns as strings.
- Adds `ingestion_timestamp`.
- Adds `source_file_name`.
- Stores the ingested data in Delta streaming tables.

### 2. Silver Layer — Cleaning and Validation

Silver reads the Bronze datasets and prepares consistent, typed, and validated records for downstream analytics.

**Intermediate processing:**

- Text cleaning and standardization.
- Date and timestamp conversion.
- Numeric type conversion.
- Business rule validation.
- Duplicate detection.
- Rejection reason generation.

**Reusable helper functions:**

- `clean_text`
- `add_validation`
- `add_duplicate_rule`
- `add_rejection_metadata`

**Silver outputs for each dataset:**

1. Validated staging dataset containing all records and validation metadata.
2. Valid dataset containing records that pass the validation rules.
3. Rejected dataset containing invalid records with rejection reasons.

**Validation metadata columns:**

- `validation_reason`
- `record_status`
- `duplicate_count`
- `rejected_timestamp`

**Standardization rules:**

- Trim leading and trailing spaces.
- Standardize machine, factory, product, category, defect, and downtime descriptions.
- Convert shift names to uppercase.
- Parse dates using `yyyy-MM-dd`.
- Parse timestamps using `yyyy-MM-dd HH:mm:ss`.
- Convert numeric columns into appropriate data types.
- Convert recognized maintenance flag values into Boolean values.

### 3. Gold Layer — Manufacturing Analytics

Gold converts validated Silver records into business-ready analytical datasets.

| Gold table                 | Business dimensions                                                      | Measures / purpose                                                                                                        |
| -------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `gold_daily_production`    | Production date, factory, product, product category                      | Units produced, ideal units, run minutes, downtime minutes, planned minutes, production count, output vs ideal percentage |
| `gold_machine_performance` | Machine, factory, production line, machine type                          | Total production, ideal production, run minutes, downtime minutes, production count, performance percentage               |
| `gold_quality_analysis`    | Product, product category, defect type, inspection result                | Inspected units, defective units, good units, inspection count, defect rate                                               |
| `gold_downtime_analysis`   | Machine, factory, production line, downtime reason, maintenance required | Total downtime minutes and downtime-event count                                                                           |

**Metric definitions:**

- Total Production = Sum of `units_produced`.
- Ideal Production = Sum of `ideal_units`.
- Output vs Ideal % = Total Units Produced / Total Ideal Units × 100.
- Machine Performance % = Actual Output / Ideal Output × 100.
- Defect Rate % = Total Defective Units / Total Inspected Units × 100.
- Total Downtime = Sum of `downtime_minutes`.
- Total Production Runs = Count of production records.
- Total Downtime Events = Count of downtime records.

Gold datasets support analysis of production efficiency, machine performance, product quality, and downtime.

---

## Data Quality Rules

The pipeline applies data-quality checks primarily in the Silver layer.

| Dataset             | Validation rules                                                                                                                                                                                                                                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Machines            | `machine_id`, `machine_name`, and `factory_id` must not be empty; installation date must be valid; ideal units per hour must be non-negative; machine ID must be unique                                                                                                                                                   |
| Production          | `production_id` and `machine_id` must not be empty; production date and timestamps must be valid; production quantities and time values must be non-negative; production end must be later than production start; production ID must be unique                                                                            |
| Quality Inspections | `inspection_id` and `production_id` must not be empty; inspection date must be valid; inspected units must be greater than zero; defective and good units must be non-negative; defective units must not exceed inspected units; inspected units must equal defective units plus good units; inspection ID must be unique |
| Machine Downtime    | `downtime_id` and `machine_id` must not be empty; downtime timestamps must be valid; downtime end must be later than downtime start; downtime minutes must be non-negative; maintenance flag must be a recognized Boolean value; downtime ID must be unique                                                               |

**Duplicate handling:** All occurrences of a duplicated business key are rejected under the documented duplicate rule rather than keeping an arbitrary first occurrence.

Detailed rules and rejection reason codes:

[`docs/data_quality_rules.md`](docs/data_quality_rules.md)

---

## Reconciliation

Reconciliation verifies that records move through Bronze, Silver, and Gold without unexplained data loss.

### Required Checks

| Check                                | Expected result                                           | Current status                |
| ------------------------------------ | --------------------------------------------------------- | ----------------------------- |
| Source CSV count vs Bronze count     | Counts should match for the same ingestion scope          | Runtime result to be recorded |
| Bronze vs Silver valid + rejected    | Every Bronze record should be accounted for               | Runtime result to be recorded |
| Duplicate-key handling               | Duplicate-key records should be accounted for as rejected | Runtime result to be recorded |
| Silver production vs Gold production | Production unit totals should reconcile                   | Runtime result to be recorded |
| Silver quality vs Gold quality       | Defective and good unit totals should reconcile           | Runtime result to be recorded |
| Silver downtime vs Gold downtime     | Downtime-minute totals should reconcile                   | Runtime result to be recorded |
| Gold table availability              | Four Gold tables should be available                      | Runtime result to be recorded |

### Reconciliation Principles

1. Compare each source CSV row count with its corresponding Bronze table count.
2. Account for every Bronze record as valid or rejected in Silver.
3. Verify that duplicate-key records are included in the rejected count.
4. Compare production unit totals between Silver and Gold.
5. Compare defective and good unit totals between Silver and Gold.
6. Compare downtime-minute totals between Silver and Gold.
7. Investigate differences in joins, aggregations, and grouping dimensions.

**No pipeline reconciliation totals are claimed in this README.** Actual counts, totals, pipeline run date, and run identifier should be recorded after executing the validation checks.

Queries and reconciliation notes:

[`docs/reconciliation.md`](docs/reconciliation.md)

---

## How to Run

1. Open the Azure Databricks workspace.

2. Confirm that the `manufacturing` catalog is available.

3. Create or confirm the `manufacturing.default` target schema.

4. Create or confirm the `manufacturing.manufacturing_schema` schema and `landing` Volume.

5. Upload the four CSV files into the Unity Catalog Volume:

   ```text
   /Volumes/manufacturing/manufacturing_schema/landing/
   ```

6. Run the source profiling notebook to inspect the source files, columns, data types, and missing values.

7. Add the Python pipeline source code to a Lakeflow Spark Declarative Pipelines pipeline.

8. Configure the pipeline target catalog as `manufacturing` and target schema as `default`.

9. Run the pipeline and inspect the Bronze, Silver validated, Silver valid, and Silver rejected datasets.

10. Review validation reasons and verify the four Gold datasets.

11. Configure a Databricks Workflow to orchestrate pipeline execution.

12. Execute validation and reconciliation checks.

13. Build or refresh the AI/BI Dashboard using the Gold datasets.

14. Record actual row counts, reconciliation totals, pipeline run date, and run identifier in the project documentation.

---

## Business Requirements Coverage

| ID    | Business requirement                          | Gold object / source                  |
| ----- | --------------------------------------------- | ------------------------------------- |
| BR-01 | Daily production analysis                     | `gold_daily_production`               |
| BR-02 | Factory-wise production analysis              | `gold_daily_production`               |
| BR-03 | Product and category production analysis      | `gold_daily_production`               |
| BR-04 | Machine-level performance analysis            | `gold_machine_performance`            |
| BR-05 | Product quality and defect analysis           | `gold_quality_analysis`               |
| BR-06 | Machine downtime and downtime-reason analysis | `gold_downtime_analysis`              |
| BR-07 | Valid and rejected record visibility          | Silver valid and rejected tables      |
| BR-08 | Source-to-Silver reconciliation               | Bronze and Silver datasets            |
| BR-09 | Pipeline orchestration                        | Lakeflow SDP and Databricks Workflows |
| BR-10 | Manufacturing reporting                       | Databricks AI/BI Dashboard            |

### Business Questions to Answer

| #  | Business question                                         | Source                           |
| -- | --------------------------------------------------------- | -------------------------------- |
| 1  | How many units were produced?                             | `gold_daily_production`          |
| 2  | What is the actual output compared with ideal production? | `gold_daily_production`          |
| 3  | Which factory produced the highest output?                | `gold_daily_production`          |
| 4  | Which product category contributes the most production?   | `gold_daily_production`          |
| 5  | Which machine produced the highest output?                | `gold_machine_performance`       |
| 6  | Which machines have the highest downtime?                 | `gold_machine_performance`       |
| 7  | What is the overall defect rate?                          | `gold_quality_analysis`          |
| 8  | Which defect type occurs most frequently?                 | `gold_quality_analysis`          |
| 9  | Which products have the highest defective units?          | `gold_quality_analysis`          |
| 10 | What are the major reasons for downtime?                  | `gold_downtime_analysis`         |
| 11 | How many records were rejected?                           | Silver rejected tables           |
| 12 | How much source data was successfully processed?          | Bronze and Silver reconciliation |

---

## Key Learnings

- **Medallion Architecture:** Separating raw ingestion, data preparation, and business aggregation into Bronze, Silver, and Gold layers.
- **Auto Loader:** Using incremental file discovery to ingest manufacturing CSV files.
- **Raw Data Preservation:** Keeping original source values in Bronze for traceability and reprocessing.
- **Data Standardization:** Cleaning text, dates, timestamps, and numeric fields before analysis.
- **Data Quality Validation:** Applying completeness, type, range, and business rule checks.
- **Duplicate Detection:** Identifying duplicate business keys and handling them through rejection rules.
- **Reusable PySpark Functions:** Building reusable functions for cleaning, validation, and rejection metadata.
- **Delta Lake:** Storing pipeline datasets in a reliable table format.
- **Lakeflow SDP:** Managing dependencies between pipeline datasets declaratively.
- **Databricks Workflows:** Organizing pipeline execution and validation tasks.
- **Manufacturing Analytics:** Transforming production, machine, quality, and downtime records into business insights.

---

## Future Improvements

1. Complete and runtime-validate all pipeline datasets and record actual execution results.
2. Add detailed source-to-Bronze and Bronze-to-Silver reconciliation totals for all four datasets.
3. Validate all Gold aggregations against their Silver source tables.
4. Add machine utilization and production-efficiency metrics where the source data supports them.
5. Enhance the dashboard with date, factory, product, machine, production-line, defect-type, and downtime-reason filters.
---

## Project Documentation

- [Data Quality Rules](docs/data_quality_rules.md)
- [Reconciliation](docs/reconciliation.md)
- [Project Review Questions and Answers](docs/project_review_questions_answers.md)

**Platform:** Azure Databricks
**Language:** Python / PySpark
**Storage:** Delta Lake
**Pipeline:** Lakeflow Spark Declarative Pipelines
**Architecture:** Medallion (Bronze → Silver → Gold)
**Orchestration:** Databricks Workflows
**Reporting:** Databricks AI/BI Dashboard
