# urn:datacontract:fraud:silver-rejected-events

## Info

*Every row of each payment whose deliveries conflict, with the reason, so conflicts stay visible without entering accepted tables.*

*   **name:** Silver rejected payment rows
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Investigate by payment\_id and reason. Conflicts from the historical source mean the published dataset is wrong and the run must not be accepted.

### Purpose

Every row of each payment whose deliveries conflict, with the reason, so conflicts stay visible without entering accepted tables.

### Limitations

Synthetic data only. A payment appears here completely or not at all.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table rejected\_events in schema silver, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### rejected\_events

*One row per rejected Bronze row, carrying its content as JSON.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  rejected\_table | string | *payment\_events*<br />• `required` |
|  reason | string | *The conflicting event\_id*<br />• `required` |
|  source | string | *historical or kafka*<br />• `required` |
|  integration\_id | string | *Integration namespace of the payment.*<br />• `required` |
|  payment\_id | string | *Rejected payment identity.*<br />• `required` |
|  partition\_day | date | *The payment\_day of a rejected event or attempt, or the availability day of a rejected label; the day whose run rewrites the row.*<br />• `required` |
|  row\_json | string | *Row content as JSON.*<br />• `required` |
|  \_run\_id | string | *Silver run that rejected the row.*<br />• `required` |

## SLA Properties
