# urn:datacontract:fraud:gold-feat-attempt-rt

## Info

*The batch layer of the fraud-snapshot-v2 windows, the customer and payment-method snapshot values each attempt would have been scored with at its start.*

*   **name:** Gold attempt snapshot features
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Training history for the streaming feature views. Join on the attempt key, or as a Feast batch source on the customer or payment-method key with event\_timestamp. Live values come from the Flink speed layer, not from this table.

### Purpose

The batch layer of the fraud-snapshot-v2 windows, the customer and payment-method snapshot values each attempt would have been scored with at its start.

### Limitations

Synthetic data only. An attempt counts when it started before the anchor; Flink's observed availability can lag that by its processing delay.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table feat\_attempt\_rt in schema gold, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### feat\_attempt\_rt

*One row per (integration\_id, payment\_id, attempt\_id), valid or not.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Integration namespace of the payment.*<br />• `required` |
|  payment\_id | string | *Payment aggregate identity.*<br />• `required` |
|  attempt\_id | string | *Attempt identity within the payment.*<br />• `required` |
|  customer\_id | string | *Customer of the attempt; null leaves the customer columns null.* |
|  payment\_method\_fingerprint | string | *Payment method of the attempt; null leaves the method columns null.* |
|  event\_timestamp | timestamp | *The attempt's started\_at, when it was scored; the anchor of its values.*<br />• `required` |
|  created | timestamp | *Commit time of the silver.attempts snapshot of the run that last recomputed the row.*<br />• `required` |
|  customer\_snapshot\_attempt\_count\_5m | integer | *The customer's other attempts with attempt time in the 5 minutes before the anchor that started before it. Null until the window is covered.* |
|  customer\_snapshot\_attempt\_count\_1h | integer | *As above over 1 hour.* |
|  customer\_snapshot\_attempt\_count\_24h | integer | *As above over 24 hours.* |
|  customer\_snapshot\_distinct\_devices\_24h | integer | *Distinct non-null device fingerprints over those 24-hour attempts.* |
|  method\_snapshot\_attempt\_count\_5m | integer | *The payment method's other attempts with attempt time in the 5 minutes before the anchor that started before it. Null until the window is covered.* |
|  method\_snapshot\_attempt\_count\_1h | integer | *As above over 1 hour.* |
|  method\_snapshot\_attempt\_count\_24h | integer | *As above over 24 hours.* |

## SLA Properties
