# Project Review Questions and Answers

Answers to eight project review questions for the **End-to-End Manufacturing Data Pipeline & Quality Analytics** project, developed using Lakeflow Spark Declarative Pipelines (SDP) on Azure Databricks.

---

## 1. Why do we preserve raw data in Bronze instead of cleaning the source immediately?

Bronze keeps the source data as it arrived. It acts as the raw record of the input files.

Keeping raw data in Bronze gives us:

- **Traceability:** cleaned values in Silver can be compared with the original values in Bronze.
- **Reprocessability:** if a validation or standardization rule changes, Silver and Gold can be rebuilt from Bronze without requesting the source files again.
- **Auditability:** we can identify what data arrived and understand why a record was accepted or rejected.
- **Safe experimentation:** we can test updated transformation rules without changing the original source data.

In this project, the four source files are ingested into Bronze with source values preserved as strings. The pipeline adds `ingestion_timestamp` and `source_file_name` for traceability.

If we cleaned the source immediately, the original values could be lost, making it harder to investigate data quality issues or reprocess the data.

---

## 2. What is the difference between a data-quality flag and rejecting a record?

A data-quality flag identifies an issue. Rejecting a record means that the record is not included in trusted Silver data or Gold reporting.

| | Flag | Reject / exclude |
|---|---|---|
| What happens | The record is marked with quality information | The record is separated from trusted reporting and stored in the rejected output |
| Use when | An issue needs to be identified or investigated | A required validation rule fails |
| Example | A validation process records a reason code for an issue | A production record has a missing production ID or invalid duration |
| Reporting | Depends on the agreed reporting rules | Rejected records are not used in Gold |
| Traceability | Quality metadata explains the issue | Rejected table and metadata retain the reason for rejection |

In this project, Silver validation assigns `record_status` as `VALID` or `REJECTED` and records the issue in `validation_reason`. Rejected records are retained in the relevant rejected tables, with `rejected_timestamp` for rejection tracking.

The project applies explicit validation rules to decide whether records are trusted. It does not treat every unusual value as valid automatically.

---

## 3. Why are business keys important when detecting duplicates?

A business key identifies a record at the level expected by the business.

In this project, the documented business keys are:

| Dataset | Business key |
|---|---|
| Machines | `machine_id` |
| Production | `production_id` |
| Quality inspections | `inspection_id` |
| Machine downtime | `downtime_id` |

For example, `machine_id` identifies a machine record. If the same machine ID appears more than once, the machine records violate the uniqueness rule.

The pipeline checks duplicates using the business key for each dataset. All occurrences of a duplicated key are rejected rather than keeping an arbitrary first record.

This prevents duplicate master or event records from inflating production, quality, or downtime reporting. Exact duplicate rows and business-key duplicates should be distinguished if both checks are implemented in a future version; the project rules specifically document business-key duplicate handling.

---

## 4. How would you investigate an invalid production value or an unusual quality result?

I would follow a structured investigation:

1. **Identify the record:** locate it in the relevant Silver rejected table using its business key.
2. **Check the validation reason:** review `validation_reason` to understand which rule failed.
3. **Compare with Bronze:** inspect the original source values using the business key and source metadata.
4. **Check related fields:** for production, review units, ideal units, production timestamps, and time values. For quality, review inspected, defective, and good units.
5. **Look for patterns:** check whether the issue occurs for one machine, product, factory, date, or source file.
6. **Understand the cause:** determine whether it is a source data-entry issue, an invalid value, or a parsing or transformation problem.
7. **Document the decision:** update the source or transformation only when the cause is understood, and keep the validation rules consistent.

For example, the quality validation checks that `inspected_units` is greater than zero, defective and good units are non-negative, defective units do not exceed inspected units, and:

`inspected_units = defective_units + good_units`

The main principle is to investigate the source and business meaning before changing a rule.

---

## 5. How can you prove that Gold metrics are consistent with the cleaned Silver data?

I would run reconciliation queries that compare trusted Silver totals with the corresponding Gold totals.

Examples:

- Compare `SUM(units_produced)` from `silver_production` with the total production units in `gold_daily_production`.
- Compare `SUM(ideal_units)` from trusted Silver production with the ideal units aggregated in `gold_daily_production`.
- Compare inspected, defective, and good unit totals from `silver_quality_inspections` with `gold_quality_analysis`.
- Compare `SUM(downtime_minutes)` from `silver_machine_downtime` with `gold_downtime_analysis`.
- Compare row counts across Bronze, Silver validated, Silver trusted, and Silver rejected tables.

The expected relationship is:

`Silver validated rows = Silver trusted rows + Silver rejected rows`

For the Gold measures, the expected difference between the trusted Silver total and the corresponding Gold total is zero, provided the joins and aggregations preserve the relevant records.

The SQL checks should be maintained in `validation/reconciliation_checks.sql`, and the actual results should be recorded in `docs/reconciliation.md`.

---

## 6. What would change if new manufacturing files arrived every day?

The pipeline could be extended from processing fixed batch files to handling new files incrementally.

Possible improvements:

- **Ingestion:** use Auto Loader with `cloud_files` to discover and process new files from the storage location.
- **Incremental processing:** configure the pipeline to process new records without reprocessing all historical data unnecessarily.
- **Duplicate handling:** check business keys across previously processed data as well as the incoming batch, because duplicates may arrive on different days.
- **Idempotency:** ensure that reprocessing the same file does not create duplicate records or inflate totals.
- **Scheduling:** schedule the pipeline or trigger it when new files arrive.
- **Monitoring:** monitor pipeline failures, schema changes, record counts, rejected records, and unusual changes in production or quality metrics.
- **Schema evolution:** define how new or changed source columns should be handled.

The current project design establishes the Bronze → Silver → Gold processing pattern. Incremental file ingestion and streaming behavior would be an extension unless they are separately implemented and verified.

---

## 7. When would you introduce separate machine, factory, and product dimension tables?

Separate dimensions become useful when the project grows and multiple datasets or reports need consistent descriptions of the same business entities.

For example:

- A **machine dimension** could maintain machine name, type, production line, factory, and installation details.
- A **factory dimension** could maintain factory-level attributes used across production and downtime reporting.
- A **product dimension** could maintain product name and category for production and quality analysis.

Dimensions are especially useful when:

- Machine, factory, or product attributes are repeated across large datasets.
- Multiple fact tables need to use the same entity definitions.
- Attribute history must be tracked, such as a machine moving to another production line.
- A star schema is needed to make Power BI or Databricks SQL reporting easier to understand and maintain.
- Data from multiple manufacturing systems needs to be combined.

The current project already uses machine information in Gold aggregations through joins with the Silver machines data. Separate conformed dimensions could be a future modeling improvement if reporting requirements become more complex.

---

## 8. How could this batch pipeline evolve toward incremental or streaming processing?

The project can evolve in stages:

1. **Incremental file ingestion:** use Auto Loader to detect newly arriving manufacturing CSV files and ingest them into Bronze.
2. **Incremental transformations:** update Silver processing so that new records are validated without unnecessarily rebuilding all historical data.
3. **Streaming or micro-batch processing:** use streaming tables where continuous processing is required and supported by the source.
4. **Event-based ingestion:** for near-real-time machine events, consider an event source such as Kafka or Azure Event Hubs instead of relying only on CSV files.
5. **Stateful data quality:** handle duplicates across batches, late-arriving events, and out-of-order timestamps.
6. **Operational monitoring:** monitor processing lag, throughput, rejected records, pipeline failures, and data quality trends.
7. **Deployment maturity:** introduce automated testing, version control, and CI/CD for pipeline changes.

A batch-first approach is useful for validating the data model and quality rules before adding the operational complexity of streaming.

---

> **Note:** This document describes possible design extensions as future improvements. Do not claim that Auto Loader, streaming ingestion, separate dimension tables, or CI/CD are implemented unless they have been added and verified in the project.
