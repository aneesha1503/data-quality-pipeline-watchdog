# Automated Data Quality & Pipeline Anomaly Watchdog

## Overview
A practical data reliability and operations project defining automated data quality checks, SQL audit queries, severity thresholds, and quarantine/remediation runbooks for operational records before they feed BI dashboards, CRM/revenue reports, or AI/automation workflows.

## Artifacts in This Repo
- [data_quality_rules.md](data_quality_rules.md) — Uniqueness, completeness, validity, business-range, and freshness rules plus P1/P2 severity and `>= 95%` pass-rate thresholds.
- [sample_anomalous_data.csv](sample_anomalous_data.csv) — 10 sample transaction records with planted anomalies (duplicate ID, negative settled amount, missing account ID, invalid currency, future timestamp, and missing owner team).
- [dq_checks.sql](dq_checks.sql) — SQL queries detecting each anomaly category and calculating clean record counts and pass rate percentage.
- [dq_alert_and_remediation_runbook.md](dq_alert_and_remediation_runbook.md) — Mermaid alert/quarantine flowchart and remediation steps by anomaly type.

## Key Operational Controls
- **Multi-Dimension Validation:** Checks uniqueness, non-null completeness, allowed domains, business bounds, and timestamp freshness before downstream consumption.
- **Severity-Driven Quarantine:** Blocks or flags bad batches on P1/P2 failures and requires re-running DQ checks after remediation.
