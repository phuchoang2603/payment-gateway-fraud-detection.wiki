# urn:datacontract:fraud:gold-feat-payment-method-daily

## Info

*7- and 30-day payment method features of fraud-history-batch-v1 at daily anchors, written only where a value changes.*

*   **name:** Gold payment-method daily features
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

For a time t, take the payment method's latest row with event\_timestamp at or before t; no row means the payment method is unknown. Never require an exact event\_timestamp match.

### Purpose

7- and 30-day payment method features of fraud-history-batch-v1 at daily anchors, written only where a value changes.

### Limitations

Synthetic data only. Values are as of the last DP3 anchor, so they lag the scored attempt by up to one day plus the DP3 delay. Windows shorter than seven days are served by the streaming features.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table feat\_payment\_method\_daily in schema gold, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### feat\_payment\_method\_daily

*One row per (integration\_id, payment\_method\_fingerprint, event\_timestamp) where a value changes.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Integration namespace of the payment method.*<br />• `required` |
|  payment\_method\_fingerprint | string | *Synthetic payment-method fingerprint.*<br />• `required` |
|  event\_timestamp | timestamp | *Anchor s, a UTC midnight; the values hold from s until the entity's next row.*<br />• `required` |
|  created | timestamp | *Commit time of the silver.attempts snapshot of the run that last recomputed the row.*<br />• `required` |
|  attempt\_count\_7d | integer | *Eligible attempts in the window. Window 7d, null until the window is covered.* |
|  amount\_sum\_minor\_7d | integer | *Sum of amount\_minor over eligible attempts. Window 7d, null until the window is covered.* |
|  decided\_count\_7d | integer | *Eligible attempts succeeded or declined before the anchor. Window 7d, null until the window is covered.* |
|  declined\_count\_7d | integer | *Eligible attempts declined before the anchor. Window 7d, null until the window is covered.* |
|  risk\_declined\_count\_7d | integer | *Eligible attempts declined by the risk policy before the anchor. Window 7d, null until the window is covered.* |
|  decline\_rate\_7d | number | *declined\_count / decided\_count; null when decided\_count is 0. Window 7d, null until the window is covered.* |
|  distinct\_merchant\_count\_7d | integer | *Distinct merchants over eligible attempts. Window 7d, null until the window is covered.* |
|  distinct\_customer\_count\_7d | integer | *Distinct customers over eligible attempts. Window 7d, null until the window is covered.* |
|  attempt\_count\_30d | integer | *Eligible attempts in the window. Window 30d, null until the window is covered.* |
|  amount\_sum\_minor\_30d | integer | *Sum of amount\_minor over eligible attempts. Window 30d, null until the window is covered.* |
|  decided\_count\_30d | integer | *Eligible attempts succeeded or declined before the anchor. Window 30d, null until the window is covered.* |
|  declined\_count\_30d | integer | *Eligible attempts declined before the anchor. Window 30d, null until the window is covered.* |
|  risk\_declined\_count\_30d | integer | *Eligible attempts declined by the risk policy before the anchor. Window 30d, null until the window is covered.* |
|  decline\_rate\_30d | number | *declined\_count / decided\_count; null when decided\_count is 0. Window 30d, null until the window is covered.* |
|  distinct\_merchant\_count\_30d | integer | *Distinct merchants over eligible attempts. Window 30d, null until the window is covered.* |
|  distinct\_customer\_count\_30d | integer | *Distinct customers over eligible attempts. Window 30d, null until the window is covered.* |

## SLA Properties
