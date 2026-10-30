# urn:datacontract:fraud:bronze-fraud-labels

## Info

*Every delivered fraud label from the historical v18 files and the labels Kafka topic, with provenance.*

*   **name:** Bronze fraud labels
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Keep every delivery. Silver collapses identical observations and checks each label against its attempt. Business columns are the payments.v1.FraudLabel fields.

### Purpose

Every delivered fraud label from the historical v18 files and the labels Kafka topic, with provenance.

### Limitations

Synthetic data only. Scenario is simulation truth and must never become a feature.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table fraud\_labels in schema bronze, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### fraud\_labels

*One row per delivered label observation.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Same dedicated synthetic namespace as the referenced payment.*<br />• `required` |
|  payment\_id | string | *Referenced payment aggregate identity.*<br />• `required` |
|  attempt\_id | string | *Referenced attempt identity.*<br />• `required` |
|  is\_fraud | boolean | *Fraud truth according to this source.*<br />• `required` |
|  occurred\_at | timestamp | *Time of the labeled business occurrence.*<br />• `required` |
|  label\_available\_at | timestamp | *Earliest time this label may be used.*<br />• `required` |
|  source | string | *LABEL\_SOURCE\_SIMULATION\_TRUTH or LABEL\_SOURCE\_CHARGEBACK.*<br />• `required` |
|  scenario | string | *Synthetic generating scenario on simulation truth only.* |
|  \_source | string | *historical or kafka.*<br />• `required` |
|  \_dataset\_version | string | *Historical dataset version; null for Kafka rows.* |
|  \_source\_file | string | *Historical Parquet object key; null for Kafka rows.* |
|  \_kafka\_topic | string | *Kafka topic; null for historical rows.* |
|  \_kafka\_partition | integer | *Kafka partition; null for historical rows.* |
|  \_kafka\_offset | integer | *Kafka offset; null for historical rows.* |
|  \_kafka\_timestamp | timestamp | *Kafka record timestamp; null for historical rows.* |
|  \_ingested\_at | timestamp | *Time the Bronze run wrote the row.*<br />• `required` |
|  \_run\_id | string | *Bronze run that wrote the row.*<br />• `required` |

## SLA Properties
