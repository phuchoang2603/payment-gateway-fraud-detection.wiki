# urn:datacontract:fraud:marts-build-info

## Info

*One row describing the latest marts build, its retention window, the days it rebuilt and the Silver snapshots it read.*

*   **name:** Marts build info
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Read window\_start and window\_end before interpreting missing days in the marts as zero.

### Purpose

One row describing the latest marts build, its retention window, the days it rebuilt and the Silver snapshots it read.

### Limitations

Holds only the latest build; earlier builds are in the DP3 run reports.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Native MergeTree table in the ClickHouse marts database. The rule placeholder {object} stands for the table.*<br />• **environment:** dev<br />• **database:** marts<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### build\_info

*Exactly one row.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  run\_id | string | *Workflow run that built the marts.*<br />• `required` |
|  mode | string | *historical for a full rebuild or incremental for a partition replace.*<br />• `required` |
|  window\_start | date | *First start day kept by the retention window.*<br />• `required` |
|  window\_end | date | *Latest start day in Silver at the pinned snapshot.*<br />• `required` |
|  rebuilt\_days | array | *Start days this build rebuilt; every day of the window for a historical build.*<br />• `required` |
|  anchor\_cap | date | *UTC day of the pinned silver.attempts commit, the chargeback-completeness cutoff.*<br />• `required` |
|  silver\_attempts\_snapshot\_id | integer | *silver.attempts snapshot the build read.*<br />• `required` |
|  silver\_labels\_snapshot\_id | integer | *silver.labels snapshot the build read.*<br />• `required` |
|  silver\_payment\_events\_snapshot\_id | integer | *silver.payment\_events snapshot of the same DP3 run.*<br />• `required` |
|  built\_at | timestamp | *Wall-clock time of the build.*<br />• `required` |

## SLA Properties
