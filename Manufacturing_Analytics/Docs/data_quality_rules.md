# Manufacturing Data Quality Rules

This document defines the data quality rules for the **End-to-End Manufacturing Data Pipeline & Quality Analytics** project.

The pipeline processes four source files:

- `machines.csv`
- `production.csv`
- `quality_inspections.csv`
- `machine_downtime.csv`

The project uses Databricks, PySpark, Delta Lake, Medallion Architecture, and Lakeflow Spark Declarative Pipelines (SDP). Data moves through Bronze, Silver, and Gold layers.

---

## 1. Known Issues in the Source Data

The source files may contain data quality issues that must be identified during processing.

| Source file | Business key | Data quality checks |
|---|---|---|
| `machines.csv` | `machine_id` | Missing machine identifiers, machine names, or factory identifiers; invalid installation dates; negative ideal production capacity; duplicate machine IDs |
| `production.csv` | `production_id` | Missing production or machine identifiers; invalid production dates and timestamps; negative production quantities or time values; invalid production duration; duplicate production IDs |
| `quality_inspections.csv` | `inspection_id` | Missing inspection or production identifiers; invalid inspection dates; zero or negative inspected units; negative defective or good units; defective units greater than inspected units; mismatch between inspected, defective, and good units; duplicate inspection IDs |
| `machine_downtime.csv` | `downtime_id` | Missing downtime or machine identifiers; invalid downtime timestamps or duration; negative downtime minutes; invalid maintenance flag values; duplicate downtime IDs |

Other possible source issues include:

- Leading or trailing spaces in text fields.
- Inconsistent capitalization in names and category fields.
- Inconsistent values in shift, defect type, and downtime reason fields.
- Date and timestamp values that cannot be parsed using the expected formats.
- Maintenance flag values outside the accepted Boolean representations.

The source data is preserved in Bronze so that original values remain available for traceability.

---

## 2. Rules by Layer

### Bronze Layer — Preserve Source Data

The Bronze layer stores the source records with minimal changes.

Rules:

- Preserve the original source values.
- Read source columns as strings.
- Do not remove duplicates or reject records in Bronze.
- Add `ingestion_timestamp` to record when the data was ingested.
- Add `source_file_name` to identify the source file.
- Keep the raw data available for investigation and reprocessing.

Bronze tables:

- `bronze_machines`
- `bronze_production`
- `bronze_quality_inspections`
- `bronze_machine_downtime`

### Silver Layer — Standardize, Validate, and Separate Records

The Silver layer standardizes source values and applies data quality validations.

Standardization rules:

- Trim leading and trailing spaces from text columns.
- Convert machine names, factory names, product names, and category values to title case where applicable.
- Convert shift values to uppercase.
- Convert defect types and downtime reasons to title case.
- Parse dates using `yyyy-MM-dd`.
- Parse timestamps using `yyyy-MM-dd HH:mm:ss`.
- Convert maintenance flag values as follows:
  - `yes`, `true`, `1` → `True`
  - `no`, `false`, `0` → `False`
  - Any other value → `null`, which is rejected by validation.

The pipeline uses reusable validation helpers:

- `clean_text`
- `add_validation`
- `add_duplicate_rule`
- `add_rejection_metadata`

Each source dataset follows this pattern:

1. Validated staging table.
2. Valid records table.
3. Rejected records table.

Silver validation adds:

- `validation_reason`
- `record_status`
- `duplicate_count`
- `rejected_timestamp` on rejected records

`record_status` identifies a record as `VALID` or `REJECTED`.

#### 2.1 Machines Validation Rules

| Rule | Validation condition | Rejection reason |
|---|---|---|
| Machine ID | `machine_id` must not be empty | `MISSING_MACHINE_ID` |
| Machine name | `machine_name` must not be empty | `MISSING_MACHINE_NAME` |
| Factory ID | `factory_id` must not be empty | `MISSING_FACTORY_ID` |
| Installation date | `installation_date` must be a valid date | `INVALID_INSTALLATION_DATE` |
| Ideal capacity | `ideal_units_per_hour` must be non-negative | `INVALID_IDEAL_CAPACITY` |
| Unique machine | `machine_id` must be unique | `DUPLICATE_MACHINE_ID` |

#### 2.2 Production Validation Rules

| Rule | Validation condition | Rejection reason |
|---|---|---|
| Production ID | `production_id` must not be empty | `MISSING_PRODUCTION_ID` |
| Machine ID | `machine_id` must not be empty | `MISSING_MACHINE_ID` |
| Production date | `production_date` must be a valid date | `INVALID_PRODUCTION_DATE` |
| Units produced | `units_produced` must be non-negative | `INVALID_UNITS_PRODUCED` |
| Ideal units | `ideal_units` must be non-negative | `INVALID_IDEAL_UNITS` |
| Production minutes | Planned, run, and downtime minutes must be non-negative | `INVALID_PRODUCTION_MINUTES` |
| Production timestamps | Production start and end timestamps must be valid | `INVALID_PRODUCTION_TIMESTAMP` |
| Production duration | `production_end` must be later than `production_start` | `INVALID_PRODUCTION_DURATION` |
| Unique production | `production_id` must be unique | `DUPLICATE_PRODUCTION_ID` |

#### 2.3 Quality Inspections Validation Rules

| Rule | Validation condition | Rejection reason |
|---|---|---|
| Inspection ID | `inspection_id` must not be empty | `MISSING_INSPECTION_ID` |
| Production ID | `production_id` must not be empty | `MISSING_PRODUCTION_ID` |
| Inspection date | `inspection_date` must be a valid date | `INVALID_INSPECTION_DATE` |
| Inspected units | `inspected_units` must be greater than zero | `INVALID_INSPECTED_UNITS` |
| Quality units | `defective_units` and `good_units` must be non-negative | `INVALID_QUALITY_UNITS` |
| Defective units limit | `defective_units` must not exceed `inspected_units` | `DEFECTIVE_UNITS_EXCEED_INSPECTED` |
| Quality units total | `inspected_units` must equal `defective_units + good_units` | `QUALITY_UNITS_MISMATCH` |
| Unique inspection | `inspection_id` must be unique | `DUPLICATE_INSPECTION_ID` |

#### 2.4 Machine Downtime Validation Rules

| Rule | Validation condition | Rejection reason |
|---|---|---|
| Downtime ID | `downtime_id` must not be empty | `MISSING_DOWNTIME_ID` |
| Machine ID | `machine_id` must not be empty | `MISSING_MACHINE_ID` |
| Downtime timestamps | Downtime start and end timestamps must be valid | `INVALID_DOWNTIME_TIMESTAMP` |
| Downtime duration | `downtime_end` must be later than `downtime_start` | `INVALID_DOWNTIME_DURATION` |
| Downtime minutes | `downtime_minutes` must be non-negative | `INVALID_DOWNTIME_MINUTES` |
| Maintenance flag | `maintenance_required` must be a recognized Boolean value | `INVALID_MAINTENANCE_FLAG` |
| Unique downtime | `downtime_id` must be unique | `DUPLICATE_DOWNTIME_ID` |

#### 2.5 Duplicate Handling

Duplicate checks use the business keys below:

- Machines: `machine_id`
- Production: `production_id`
- Quality inspections: `inspection_id`
- Machine downtime: `downtime_id`

All records belonging to a duplicated business key are rejected. The pipeline does not arbitrarily keep one occurrence.

Silver tables:

| Dataset | Valid table | Validated staging table | Rejected table |
|---|---|---|---|
| Machines | `silver_machines` | `silver_machines_validated` | `silver_machines_rejected` |
| Production | `silver_production` | `silver_production_validated` | `silver_production_rejected` |
| Quality inspections | `silver_quality_inspections` | `silver_quality_inspections_validated` | `silver_quality_inspections_rejected` |
| Machine downtime | `silver_machine_downtime` | `silver_machine_downtime_validated` | `silver_machine_downtime_rejected` |

### Gold Layer — Trusted Business Reporting

The Gold layer contains business-level aggregates created from trusted Silver records.

Rules:

- Use valid Silver records for reporting.
- Do not use rejected records in Gold calculations.
- Aggregate data according to the business purpose of each Gold table.
- Preserve reconciliation between Silver trusted data and Gold totals.
- Avoid changing the meaning of source measures during aggregation.

Gold tables:

| Gold table | Purpose |
|---|---|
| `gold_daily_production` | Daily production analysis by date, factory, and product |
| `gold_machine_performance` | Machine-level production and performance analysis |
| `gold_quality_analysis` | Product and defect-level quality analysis |
| `gold_downtime_analysis` | Machine downtime analysis by reason and maintenance requirement |

---

## 3. Flag vs. Reject

A record is rejected when it fails a required validation rule and cannot be treated as trusted data for reporting.

Examples of rejected records:

- Missing business keys.
- Invalid dates or timestamps.
- Negative production, capacity, or downtime values where non-negative values are required.
- Invalid production or downtime durations.
- Quality quantity inconsistencies.
- Invalid maintenance flag values.
- Duplicate business keys.

The pipeline records the reason for rejection in `validation_reason`.

A record that passes all required validation rules is marked `VALID` and is written to the corresponding Silver valid table.

The pipeline rejects all occurrences of a duplicated business key rather than choosing one record to retain.

---

## 4. Quality Flag Columns (Silver)

The Silver validation process uses the following metadata columns:

| Column | Purpose |
|---|---|
| `record_status` | Identifies whether a record is `VALID` or `REJECTED` |
| `validation_reason` | Stores the reason code or reasons why a record failed validation |
| `duplicate_count` | Records the duplicate count for the business key |
| `rejected_timestamp` | Records when a rejected record was identified or written to the rejected output |

Rejected records are retained in the corresponding rejected tables for investigation and traceability.

---

## 5. Pipeline Expectations (Lakeflow)

The project uses Lakeflow Spark Declarative Pipelines (SDP) to organize the data pipeline.

Expected pipeline behavior:

- Ingest all four source CSV files into Bronze.
- Preserve raw source values and add ingestion metadata.
- Build validated staging outputs for each Silver dataset.
- Apply standardization and validation rules consistently.
- Separate valid and rejected records.
- Include rejection metadata for records that fail validation.
- Build Gold aggregates from trusted Silver records.
- Make data quality and reconciliation results available for review.

The project documentation describes reusable validation helper functions for applying these rules. It does not establish that declarative `CONSTRAINT EXPECT` statements are used.

---

## 6. Investigating Suspicious Values

When a suspicious value or rejected record is found:

1. Identify the affected source dataset and business key.
2. Check the corresponding Silver rejected table.
3. Review `validation_reason` to identify the failed rule.
4. Review `duplicate_count` when the issue relates to duplicate business keys.
5. Compare the rejected record with the original Bronze record using the business key and source metadata.
6. Confirm whether the issue originated in the source data or during parsing and standardization.
7. Correct the source or transformation logic only when the cause is understood.
8. Reprocess the data using the agreed pipeline process.

Bronze should remain unchanged so that the original source values are available for investigation.

---

## 7. Issue Summary

Complete this section after running the pipeline. Do not enter estimated counts.

| Dataset | Bronze records | Valid Silver records | Rejected Silver records | Main rejection reasons |
|---|---:|---:|---:|---|
| Machines | TODO | TODO | TODO | TODO |
| Production | TODO | TODO | TODO | TODO |
| Quality inspections | TODO | TODO | TODO | TODO |
| Machine downtime | TODO | TODO | TODO | TODO |

Additional observations:

- Total records ingested: TODO
- Total valid records: TODO
- Total rejected records: TODO
- Most common rejection reason: TODO
- Any unexpected data quality issue: TODO

---

## 8. Assumptions and Decisions

- The expected date format is `yyyy-MM-dd`.
- The expected timestamp format is `yyyy-MM-dd HH:mm:ss`.
- Maintenance flag values are interpreted using the accepted values `yes`, `true`, `1`, `no`, `false`, and `0`, without case sensitivity after standardization.
- Unrecognized maintenance flag values are converted to `null` and rejected by validation.
- Numeric production, capacity, and downtime measures covered by the rules must be non-negative.
- `inspected_units` must be greater than zero.
- `inspected_units` must equal `defective_units + good_units`.
- Production end time must be later than production start time.
- Downtime end time must be later than downtime start time.
- All occurrences of a duplicate business key are rejected.
- Bronze preserves source values; data standardization and validation take place in Silver.
- Gold reporting is based on trusted Silver records.
- Actual record counts and rejection summaries must be filled from pipeline execution results. They must not be estimated.
