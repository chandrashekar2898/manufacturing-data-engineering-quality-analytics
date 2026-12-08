# Reconciliation

This document verifies that data moved through the Bronze → Silver → Gold layers completely and correctly in the **End-to-End Manufacturing Data Pipeline & Quality Analytics** project.

Every source record should be accounted for as a trusted Silver record or a rejected record with a documented reason. Gold aggregates should reconcile with the trusted Silver data from which they are built.

> Fill every `TODO` with the actual values from your pipeline run. Keep the executable checks in `validation/reconciliation_checks.sql`. Do not estimate counts or totals.

## 1. Reconciliation Objectives

- Source row counts equal Bronze row counts for all four source files.
- Every Bronze record is accounted for in the Silver validation process.
- Silver trusted and rejected records reconcile to the corresponding validated staging records.
- Gold totals equal the relevant Silver trusted totals.
- Every difference is explained by a documented validation rule or transformation.
- Re-running the pipeline against unchanged source data produces consistent counts and totals.

## 2. Row Count Reconciliation

Complete this table using actual pipeline results.

| Dataset | Stage | Object | Row count | Notes |
|---|---|---|---:|---|
| Machines | Source | `machines.csv` | `TODO` | Source file count |
| Machines | Bronze | `bronze_machines` | `TODO` | Should equal source |
| Machines | Silver validated | `silver_machines_validated` | `TODO` | Before valid/rejected split |
| Machines | Silver trusted | `silver_machines` | `TODO` | Used by Gold |
| Machines | Silver rejected | `silver_machines_rejected` | `TODO` | Must have rejection reason |
| Production | Source | `production.csv` | `TODO` | Source file count |
| Production | Bronze | `bronze_production` | `TODO` | Should equal source |
| Production | Silver validated | `silver_production_validated` | `TODO` | Before valid/rejected split |
| Production | Silver trusted | `silver_production` | `TODO` | Used by Gold |
| Production | Silver rejected | `silver_production_rejected` | `TODO` | Must have rejection reason |
| Quality inspections | Source | `quality_inspections.csv` | `TODO` | Source file count |
| Quality inspections | Bronze | `bronze_quality_inspections` | `TODO` | Should equal source |
| Quality inspections | Silver validated | `silver_quality_inspections_validated` | `TODO` | Before valid/rejected split |
| Quality inspections | Silver trusted | `silver_quality_inspections` | `TODO` | Used by Gold |
| Quality inspections | Silver rejected | `silver_quality_inspections_rejected` | `TODO` | Must have rejection reason |
| Machine downtime | Source | `machine_downtime.csv` | `TODO` | Source file count |
| Machine downtime | Bronze | `bronze_machine_downtime` | `TODO` | Should equal source |
| Machine downtime | Silver validated | `silver_machine_downtime_validated` | `TODO` | Before valid/rejected split |
| Machine downtime | Silver trusted | `silver_machine_downtime` | `TODO` | Used by Gold |
| Machine downtime | Silver rejected | `silver_machine_downtime_rejected` | `TODO` | Must have rejection reason |

**Formula for each dataset:**

`Bronze rows = Silver trusted rows + Silver rejected rows`

Also verify:

`Silver validated rows = Silver trusted rows + Silver rejected rows`

| Dataset | Bronze rows | Silver trusted | Silver rejected | Difference |
|---|---:|---:|---:|---:|
| Machines | `TODO` | `TODO` | `TODO` | `TODO` |
| Production | `TODO` | `TODO` | `TODO` | `TODO` |
| Quality inspections | `TODO` | `TODO` | `TODO` | `TODO` |
| Machine downtime | `TODO` | `TODO` | `TODO` | `TODO` |

Expected difference: `0` for every dataset, assuming every Bronze row enters the Silver validation flow and each row is classified exactly once.

## 3. Rejected Records and Validation Reasons

The project rejects records that fail required validation rules. All occurrences of a duplicated business key are rejected; the pipeline does not keep an arbitrary first occurrence.

Fill the counts from the corresponding Silver rejected tables. A record may fail more than one rule, so reason counts may exceed the number of distinct rejected records.

### 3.1 Machines

| Reason | Rule | Count | Treatment | In Gold? |
|---|---|---:|---|---|
| Missing machine ID | `MISSING_MACHINE_ID` | `TODO` | Rejected | No |
| Missing machine name | `MISSING_MACHINE_NAME` | `TODO` | Rejected | No |
| Missing factory ID | `MISSING_FACTORY_ID` | `TODO` | Rejected | No |
| Invalid installation date | `INVALID_INSTALLATION_DATE` | `TODO` | Rejected | No |
| Invalid ideal capacity | `INVALID_IDEAL_CAPACITY` | `TODO` | Rejected | No |
| Duplicate machine ID | `DUPLICATE_MACHINE_ID` | `TODO` | All duplicate-key occurrences rejected | No |
| **Distinct rejected machine records** | | `TODO` | | **No** |

### 3.2 Production

| Reason | Rule | Count | Treatment | In Gold? |
|---|---|---:|---|---|
| Missing production ID | `MISSING_PRODUCTION_ID` | `TODO` | Rejected | No |
| Missing machine ID | `MISSING_MACHINE_ID` | `TODO` | Rejected | No |
| Invalid production date | `INVALID_PRODUCTION_DATE` | `TODO` | Rejected | No |
| Invalid units produced | `INVALID_UNITS_PRODUCED` | `TODO` | Rejected | No |
| Invalid ideal units | `INVALID_IDEAL_UNITS` | `TODO` | Rejected | No |
| Invalid production minutes | `INVALID_PRODUCTION_MINUTES` | `TODO` | Rejected | No |
| Invalid production timestamp | `INVALID_PRODUCTION_TIMESTAMP` | `TODO` | Rejected | No |
| Invalid production duration | `INVALID_PRODUCTION_DURATION` | `TODO` | Rejected | No |
| Duplicate production ID | `DUPLICATE_PRODUCTION_ID` | `TODO` | All duplicate-key occurrences rejected | No |
| **Distinct rejected production records** | | `TODO` | | **No** |

### 3.3 Quality Inspections

| Reason | Rule | Count | Treatment | In Gold? |
|---|---|---:|---|---|
| Missing inspection ID | `MISSING_INSPECTION_ID` | `TODO` | Rejected | No |
| Missing production ID | `MISSING_PRODUCTION_ID` | `TODO` | Rejected | No |
| Invalid inspection date | `INVALID_INSPECTION_DATE` | `TODO` | Rejected | No |
| Invalid inspected units | `INVALID_INSPECTED_UNITS` | `TODO` | Rejected | No |
| Invalid quality units | `INVALID_QUALITY_UNITS` | `TODO` | Rejected | No |
| Defective units exceed inspected units | `DEFECTIVE_UNITS_EXCEED_INSPECTED` | `TODO` | Rejected | No |
| Quality units mismatch | `QUALITY_UNITS_MISMATCH` | `TODO` | Rejected | No |
| Duplicate inspection ID | `DUPLICATE_INSPECTION_ID` | `TODO` | All duplicate-key occurrences rejected | No |
| **Distinct rejected inspection records** | | `TODO` | | **No** |

### 3.4 Machine Downtime

| Reason | Rule | Count | Treatment | In Gold? |
|---|---|---:|---|---|
| Missing downtime ID | `MISSING_DOWNTIME_ID` | `TODO` | Rejected | No |
| Missing machine ID | `MISSING_MACHINE_ID` | `TODO` | Rejected | No |
| Invalid downtime timestamp | `INVALID_DOWNTIME_TIMESTAMP` | `TODO` | Rejected | No |
| Invalid downtime duration | `INVALID_DOWNTIME_DURATION` | `TODO` | Rejected | No |
| Invalid downtime minutes | `INVALID_DOWNTIME_MINUTES` | `TODO` | Rejected | No |
| Invalid maintenance flag | `INVALID_MAINTENANCE_FLAG` | `TODO` | Rejected | No |
| Duplicate downtime ID | `DUPLICATE_DOWNTIME_ID` | `TODO` | All duplicate-key occurrences rejected | No |
| **Distinct rejected downtime records** | | `TODO` | | **No** |

> Do not add the reason counts to calculate distinct rejected rows. Use `COUNT(*)` on the rejected table for the distinct rejected-record total. Use reason-level counts only to explain why records were rejected.

## 4. Key Total Reconciliation

Compare trusted Silver measures with the Gold tables that aggregate them. The Gold tables use left joins to machine or production reference data as described in the project design. Confirm that joins preserve the expected fact rows and totals.

| Measure | Silver trusted source | Gold table / measure | Silver total | Gold total | Difference |
|---|---|---|---:|---:|---:|
| Units produced | `silver_production.units_produced` | `gold_daily_production.total_units_produced` | `TODO` | `TODO` | `TODO` |
| Ideal units | `silver_production.ideal_units` | `gold_daily_production.total_ideal_units` | `TODO` | `TODO` | `TODO` |
| Run minutes | `silver_production.run_minutes` | `gold_daily_production.total_run_minutes` | `TODO` | `TODO` | `TODO` |
| Production downtime minutes | `silver_production.downtime_minutes` | `gold_daily_production.total_downtime_minutes` | `TODO` | `TODO` | `TODO` |
| Planned minutes | `silver_production.planned_minutes` | `gold_daily_production.total_planned_minutes` | `TODO` | `TODO` | `TODO` |
| Inspected units | `silver_quality_inspections.inspected_units` | `gold_quality_analysis.total_inspected_units` | `TODO` | `TODO` | `TODO` |
| Defective units | `silver_quality_inspections.defective_units` | `gold_quality_analysis.total_defective_units` | `TODO` | `TODO` | `TODO` |
| Good units | `silver_quality_inspections.good_units` | `gold_quality_analysis.total_good_units` | `TODO` | `TODO` | `TODO` |
| Downtime minutes | `silver_machine_downtime.downtime_minutes` | `gold_downtime_analysis.total_downtime_minutes` | `TODO` | `TODO` | `TODO` |

**Pass criteria:** Silver trusted totals and their corresponding Gold totals should match, with a difference of `0`, unless a documented grouping or join condition explains a difference.

The Gold performance percentages are derived metrics and should be validated separately:

- Production output vs. ideal percentage = total units produced / total ideal units × 100.
- Machine performance percentage = actual units produced / ideal units × 100.
- Defect rate percentage = defective units / inspected units × 100.

## 5. Gold Table Checks

| Gold table | Check | Expected | Actual | Status |
|---|---|---|---|---|
| `gold_daily_production` | Sum of daily units produced equals trusted Silver production units | Equal | `TODO` | `TODO` |
| `gold_daily_production` | Sum of ideal units equals trusted Silver ideal units | Equal | `TODO` | `TODO` |
| `gold_machine_performance` | Sum of machine output equals trusted Silver production units | Equal | `TODO` | `TODO` |
| `gold_quality_analysis` | Sum of inspected units equals trusted Silver inspected units | Equal | `TODO` | `TODO` |
| `gold_quality_analysis` | Sum of defective units equals trusted Silver defective units | Equal | `TODO` | `TODO` |
| `gold_quality_analysis` | Sum of good units equals trusted Silver good units | Equal | `TODO` | `TODO` |
| `gold_downtime_analysis` | Sum of downtime minutes equals trusted Silver downtime minutes | Equal | `TODO` | `TODO` |

## 6. Validation Queries

Save the queries in `validation/reconciliation_checks.sql`. Replace `<catalog>.<schema>` with the actual catalog and schema used by your Databricks project. Confirm the actual column names in your tables before running the queries.

### 6.1 Row Counts Across Layers

```sql
-- Machines
SELECT 'machines_bronze' AS object_name, COUNT(*) AS row_count
FROM <catalog>.<schema>.bronze_machines
UNION ALL
SELECT 'machines_validated', COUNT(*)
FROM <catalog>.<schema>.silver_machines_validated
UNION ALL
SELECT 'machines_trusted', COUNT(*)
FROM <catalog>.<schema>.silver_machines
UNION ALL
SELECT 'machines_rejected', COUNT(*)
FROM <catalog>.<schema>.silver_machines_rejected;

-- Production
SELECT 'production_bronze' AS object_name, COUNT(*) AS row_count
FROM <catalog>.<schema>.bronze_production
UNION ALL
SELECT 'production_validated', COUNT(*)
FROM <catalog>.<schema>.silver_production_validated
UNION ALL
SELECT 'production_trusted', COUNT(*)
FROM <catalog>.<schema>.silver_production
UNION ALL
SELECT 'production_rejected', COUNT(*)
FROM <catalog>.<schema>.silver_production_rejected;

-- Quality inspections
SELECT 'quality_bronze' AS object_name, COUNT(*) AS row_count
FROM <catalog>.<schema>.bronze_quality_inspections
UNION ALL
SELECT 'quality_validated', COUNT(*)
FROM <catalog>.<schema>.silver_quality_inspections_validated
UNION ALL
SELECT 'quality_trusted', COUNT(*)
FROM <catalog>.<schema>.silver_quality_inspections
UNION ALL
SELECT 'quality_rejected', COUNT(*)
FROM <catalog>.<schema>.silver_quality_inspections_rejected;

-- Machine downtime
SELECT 'downtime_bronze' AS object_name, COUNT(*) AS row_count
FROM <catalog>.<schema>.bronze_machine_downtime
UNION ALL
SELECT 'downtime_validated', COUNT(*)
FROM <catalog>.<schema>.silver_machine_downtime_validated
UNION ALL
SELECT 'downtime_trusted', COUNT(*)
FROM <catalog>.<schema>.silver_machine_downtime
UNION ALL
SELECT 'downtime_rejected', COUNT(*)
FROM <catalog>.<schema>.silver_machine_downtime_rejected;
```

### 6.2 Verify Every Validated Record Is Accounted For

```sql
SELECT
  'machines' AS dataset,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_machines_validated) AS validated_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_machines) AS trusted_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_machines_rejected) AS rejected_rows;

SELECT
  'production' AS dataset,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_production_validated) AS validated_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_production) AS trusted_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_production_rejected) AS rejected_rows;

SELECT
  'quality_inspections' AS dataset,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_quality_inspections_validated) AS validated_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_quality_inspections) AS trusted_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_quality_inspections_rejected) AS rejected_rows;

SELECT
  'machine_downtime' AS dataset,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_machine_downtime_validated) AS validated_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_machine_downtime) AS trusted_rows,
  (SELECT COUNT(*) FROM <catalog>.<schema>.silver_machine_downtime_rejected) AS rejected_rows;
```

For each dataset, verify:

`validated_rows = trusted_rows + rejected_rows`

### 6.3 Rejection Reason Counts

```sql
SELECT validation_reason, COUNT(*) AS rejected_count
FROM <catalog>.<schema>.silver_machines_rejected
GROUP BY validation_reason
ORDER BY rejected_count DESC;

SELECT validation_reason, COUNT(*) AS rejected_count
FROM <catalog>.<schema>.silver_production_rejected
GROUP BY validation_reason
ORDER BY rejected_count DESC;

SELECT validation_reason, COUNT(*) AS rejected_count
FROM <catalog>.<schema>.silver_quality_inspections_rejected
GROUP BY validation_reason
ORDER BY rejected_count DESC;

SELECT validation_reason, COUNT(*) AS rejected_count
FROM <catalog>.<schema>.silver_machine_downtime_rejected
GROUP BY validation_reason
ORDER BY rejected_count DESC;
```

If `validation_reason` stores multiple reason codes in one string, adapt the query to the actual representation before counting individual reasons.

### 6.4 Production Totals: Silver Trusted vs. Gold

```sql
SELECT
  s.silver_units_produced,
  g.gold_units_produced,
  s.silver_units_produced - g.gold_units_produced AS difference
FROM
  (
    SELECT SUM(units_produced) AS silver_units_produced
    FROM <catalog>.<schema>.silver_production
  ) s
CROSS JOIN
  (
    SELECT SUM(total_units_produced) AS gold_units_produced
    FROM <catalog>.<schema>.gold_daily_production
  ) g;
```

### 6.5 Quality Totals: Silver Trusted vs. Gold

```sql
SELECT
  s.silver_defective_units,
  g.gold_defective_units,
  s.silver_defective_units - g.gold_defective_units AS difference
FROM
  (
    SELECT SUM(defective_units) AS silver_defective_units
    FROM <catalog>.<schema>.silver_quality_inspections
  ) s
CROSS JOIN
  (
    SELECT SUM(total_defective_units) AS gold_defective_units
    FROM <catalog>.<schema>.gold_quality_analysis
  ) g;
```

```sql
SELECT
  s.silver_good_units,
  g.gold_good_units,
  s.silver_good_units - g.gold_good_units AS difference
FROM
  (
    SELECT SUM(good_units) AS silver_good_units
    FROM <catalog>.<schema>.silver_quality_inspections
  ) s
CROSS JOIN
  (
    SELECT SUM(total_good_units) AS gold_good_units
    FROM <catalog>.<schema>.gold_quality_analysis
  ) g;
```

### 6.6 Downtime Totals: Silver Trusted vs. Gold

```sql
SELECT
  s.silver_downtime_minutes,
  g.gold_downtime_minutes,
  s.silver_downtime_minutes - g.gold_downtime_minutes AS difference
FROM
  (
    SELECT SUM(downtime_minutes) AS silver_downtime_minutes
    FROM <catalog>.<schema>.silver_machine_downtime
  ) s
CROSS JOIN
  (
    SELECT SUM(total_downtime_minutes) AS gold_downtime_minutes
    FROM <catalog>.<schema>.gold_downtime_analysis
  ) g;
```

### 6.7 Duplicate Business Keys in Trusted Silver

Each query should return zero rows.

```sql
SELECT machine_id, COUNT(*) AS cnt
FROM <catalog>.<schema>.silver_machines
GROUP BY machine_id
HAVING COUNT(*) > 1;

SELECT production_id, COUNT(*) AS cnt
FROM <catalog>.<schema>.silver_production
GROUP BY production_id
HAVING COUNT(*) > 1;

SELECT inspection_id, COUNT(*) AS cnt
FROM <catalog>.<schema>.silver_quality_inspections
GROUP BY inspection_id
HAVING COUNT(*) > 1;

SELECT downtime_id, COUNT(*) AS cnt
FROM <catalog>.<schema>.silver_machine_downtime
GROUP BY downtime_id
HAVING COUNT(*) > 1;
```

> The table and column names above follow the project documentation. Confirm aggregate output column names such as `total_units_produced`, `total_defective_units`, and `total_downtime_minutes` against the actual Gold table definitions.

## 7. Differences and Explanations

| Difference | Amount | Explanation |
|---|---:|---|
| Machines Bronze vs. source rows | `TODO` | Expected `0`; investigate ingestion if not zero |
| Production Bronze vs. source rows | `TODO` | Expected `0`; investigate ingestion if not zero |
| Quality inspections Bronze vs. source rows | `TODO` | Expected `0`; investigate ingestion if not zero |
| Machine downtime Bronze vs. source rows | `TODO` | Expected `0`; investigate ingestion if not zero |
| Bronze / validated vs. Silver trusted plus rejected | `TODO` | Expected `0`; every record must be classified |
| Silver production vs. Gold production totals | `TODO` | Expected `0`; investigate joins or aggregation |
| Silver quality vs. Gold quality totals | `TODO` | Expected `0`; investigate joins or aggregation |
| Silver downtime vs. Gold downtime totals | `TODO` | Expected `0`; investigate joins or aggregation |

Every non-zero difference must be investigated and explained before the Gold results are treated as reconciled.

## 8. Sign-off Checklist

- [ ] Source row count equals Bronze row count for all four files.
- [ ] Every validated Silver record is classified as trusted or rejected.
- [ ] All rejected records have a documented validation reason.
- [ ] Duplicate business keys do not remain in trusted Silver tables.
- [ ] Silver trusted production totals equal the corresponding Gold totals.
- [ ] Silver trusted quality totals equal the corresponding Gold totals.
- [ ] Silver trusted downtime totals equal the corresponding Gold totals.
- [ ] Any non-zero difference is investigated and explained.
- [ ] Reconciliation is re-run after a full pipeline refresh.

**Run date:** `TODO`  
**Pipeline run ID:** `TODO`  
**Catalog and schema:** `TODO`  
**Result:** `TODO`

## 9. Rerun Behavior

The pipeline should produce consistent results when rerun against unchanged source files and unchanged validation rules.

After a full refresh:

- Compare source and Bronze row counts again.
- Recheck validated, trusted, and rejected Silver counts.
- Recheck rejection reason counts.
- Recalculate Gold totals and compare them with trusted Silver totals.
- Investigate any unexplained change before publishing or relying on the dashboard.

A changed source file, validation rule, or pipeline transformation may legitimately change the results. Record such changes when comparing runs.
