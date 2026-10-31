# urn:datacontract:fraud:gold-feat-customer-daily

## Info

*7- and 30-day customer features of fraud-history-batch-v1 at daily anchors, written only where a value changes.*

*   **name:** Gold customer daily features
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

For a time t, take the customer's latest row with event\_timestamp at or before t; no row means the customer is unknown. Never require an exact event\_timestamp match.

### Purpose

7- and 30-day customer features of fraud-history-batch-v1 at daily anchors, written only where a value changes.

### Limitations

Synthetic data only. Values are as of the last DP3 anchor, so they lag the scored attempt by up to one day plus the DP3 delay. Windows shorter than seven days are served by the streaming features.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table feat\_customer\_daily in schema gold, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### feat\_customer\_daily

*One row per (integration\_id, customer\_id, event\_timestamp) where a value changes.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Integration namespace of the customer.*<br />• `required` |
|  customer\_id | string | *Gateway customer identity.*<br />• `required` |
|  event\_timestamp | timestamp | *Anchor s, a UTC midnight; the values hold from s until the entity's next row.*<br />• `required` |
|  created | timestamp | *Commit time of the silver.attempts snapshot of the run that last recomputed the row.*<br />• `required` |
|  attempt\_count\_7d | integer | *Eligible attempts in the window. Window 7d, null until the window is covered.* |
|  amount\_sum\_minor\_7d | integer | *Sum of amount\_minor over eligible attempts. Window 7d, null until the window is covered.* |
|  decided\_count\_7d | integer | *Eligible attempts succeeded or declined before the anchor. Window 7d, null until the window is covered.* |
|  declined\_count\_7d | integer | *Eligible attempts declined before the anchor. Window 7d, null until the window is covered.* |
|  risk\_declined\_count\_7d | integer | *Eligible attempts declined by the risk policy before the anchor. Window 7d, null until the window is covered.* |
|  decline\_rate\_7d | number | *declined\_count / decided\_count; null when decided\_count is 0. Window 7d, null until the window is covered.* |
|  distinct\_merchant\_count\_7d | integer | *Distinct merchants over eligible attempts. Window 7d, null until the window is covered.* |
|  distinct\_device\_count\_7d | integer | *Distinct non-null device fingerprints over eligible attempts. Window 7d, null until the window is covered.* |
|  distinct\_payment\_method\_count\_7d | integer | *Distinct payment-method fingerprints over eligible attempts. Window 7d, null until the window is covered.* |
|  attempt\_count\_30d | integer | *Eligible attempts in the window. Window 30d, null until the window is covered.* |
|  amount\_sum\_minor\_30d | integer | *Sum of amount\_minor over eligible attempts. Window 30d, null until the window is covered.* |
|  decided\_count\_30d | integer | *Eligible attempts succeeded or declined before the anchor. Window 30d, null until the window is covered.* |
|  declined\_count\_30d | integer | *Eligible attempts declined before the anchor. Window 30d, null until the window is covered.* |
|  risk\_declined\_count\_30d | integer | *Eligible attempts declined by the risk policy before the anchor. Window 30d, null until the window is covered.* |
|  decline\_rate\_30d | number | *declined\_count / decided\_count; null when decided\_count is 0. Window 30d, null until the window is covered.* |
|  distinct\_merchant\_count\_30d | integer | *Distinct merchants over eligible attempts. Window 30d, null until the window is covered.* |
|  distinct\_device\_count\_30d | integer | *Distinct non-null device fingerprints over eligible attempts. Window 30d, null until the window is covered.* |
|  distinct\_payment\_method\_count\_30d | integer | *Distinct payment-method fingerprints over eligible attempts. Window 30d, null until the window is covered.* |

## SLA Properties
