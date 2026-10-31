# urn:datacontract:fraud:gold-label-attempt

## Info

*The earliest linked label of each attempt per label source, keyed for point-in-time joins with the feature tables.*

*   **name:** Gold attempt labels
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Filter label\_available\_at <= the training cutoff, then use the rows as the Feast entity dataframe on the customer or payment-method key and event\_timestamp, or join feat\_attempt\_rt on the attempt key. Simulation truth and chargebacks are separate rows; a missing chargeback is not a negative.

### Purpose

The earliest linked label of each attempt per label source, keyed for point-in-time joins with the feature tables.

### Limitations

Synthetic data only. Simulation truth is an oracle that production would not have; chargebacks arrive 7 to 21 days after success.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table label\_attempt in schema gold, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### label\_attempt

*One row per (integration\_id, payment\_id, attempt\_id, label\_source).*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Integration namespace of the payment.*<br />• `required` |
|  payment\_id | string | *Payment aggregate identity.*<br />• `required` |
|  attempt\_id | string | *Attempt identity within the payment.*<br />• `required` |
|  customer\_id | string | *Customer of the attempt, the customer feature join key.*<br />• `required` |
|  payment\_method\_fingerprint | string | *Payment method of the attempt, the payment-method feature join key.*<br />• `required` |
|  event\_timestamp | timestamp | *The attempt's started\_at, when it was scored: the point-in-time join time for every feature table.*<br />• `required` |
|  label | boolean | *is\_fraud of the earliest observation from this source.*<br />• `required` |
|  label\_source | string | *LABEL\_SOURCE\_SIMULATION\_TRUTH or LABEL\_SOURCE\_CHARGEBACK.*<br />• `required` |
|  label\_available\_at | timestamp | *Earliest time the label may be used.*<br />• `required` |
|  occurred\_at | timestamp | *Time of the labeled business occurrence.*<br />• `required` |

## SLA Properties
