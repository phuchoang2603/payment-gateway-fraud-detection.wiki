# urn:datacontract:fraud:gold-feat-stream-customer

## Info

*Flink snapshot journal persisted by Feast feature writer.*

*   **name:** Gold customer stream features
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Natural-key point-in-time retrieval over configured epochs; unknown coverage remains null.

### Purpose

Flink snapshot journal persisted by Feast feature writer.

### Limitations

Synthetic data only. Event time is one microsecond after the online write time; created breaks ties.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg stream table read through the ClickHouse lakehouse database.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### feat\_stream\_customer

*One row per epoch and journal coordinate.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *No description.* |
|  customer\_id | string | *No description.* |
|  event\_timestamp | timestamp | *No description.* |
|  created | timestamp | *No description.* |
|  epoch | string | *No description.* |
|  revision | integer | *No description.* |
|  \_kafka\_partition | integer | *No description.* |
|  \_kafka\_offset | integer | *No description.* |
|  customer\_snapshot\_attempt\_count\_5m | integer | *No description.* |
|  customer\_snapshot\_attempt\_count\_1h | integer | *No description.* |
|  customer\_snapshot\_attempt\_count\_24h | integer | *No description.* |
|  customer\_snapshot\_distinct\_devices\_24h | integer | *No description.* |

## SLA Properties
