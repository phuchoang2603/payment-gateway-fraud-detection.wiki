# urn:datacontract:fraud:marts-fact-payment-attempt

## Info

*One row per lifecycle-valid Silver attempt inside the retention window, with its risk decision, outcome, earliest simulation-truth label and earliest chargeback.*

*   **name:** Payment attempt fact
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Filter on started\_at for time ranges, which prunes by partition and primary key; filter on customer\_id or payment\_method\_fingerprint for investigations, which uses the bloom-filter indexes. Join dim\_customer point-in-time on started\_at.

### Purpose

One row per lifecycle-valid Silver attempt inside the retention window, with its risk decision, outcome, earliest simulation-truth label and earliest chargeback.

### Limitations

Synthetic data only. truth\_is\_fraud and truth\_scenario are a synthetic oracle. A missing chargeback is not a negative, and recent attempts may still receive one.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Native MergeTree table in the ClickHouse marts database. The rule placeholder {object} stands for the table and {table:name} for another table of the same build.*<br />• **environment:** dev<br />• **database:** marts<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### fact\_payment\_attempt

*One row per (integration\_id, payment\_id, attempt\_id); ordered by (integration\_id, toDate(started\_at), merchant\_id, started\_at).*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Integration namespace of the payment.*<br />• `required` |
|  payment\_id | string | *Payment aggregate identity.*<br />• `required` |
|  attempt\_id | string | *Attempt identity within the payment.*<br />• `required` |
|  merchant\_id | string | *Gateway merchant identity.*<br />• `required` |
|  customer\_id | string | *Gateway customer identity; bloom-filter indexed.*<br />• `required` |
|  payment\_method\_fingerprint | string | *Synthetic payment-method fingerprint; bloom-filter indexed.*<br />• `required` |
|  payment\_method\_type | string | *Payment method category.*<br />• `required` |
|  device\_fingerprint | string | *Observed synthetic device fingerprint.* |
|  amount\_minor | integer | *Checkout total in minor units.*<br />• `required` |
|  currency | string | *Checkout currency.*<br />• `required` |
|  started\_at | timestamp | *AttemptStarted occurrence time.*<br />• `required` |
|  attempted\_at | timestamp | *Client attempt time from the signals.* |
|  risk\_outcome | string | *RISK\_OUTCOME\_APPROVE or RISK\_OUTCOME\_DECLINE when a decision exists.* |
|  risk\_score | number | *Optional model risk score; minmax indexed.* |
|  policy\_version | string | *Evaluated policy version.* |
|  model\_version | string | *Evaluated model version when a model was used.* |
|  outcome | string | *succeeded, declined, unknown or pending; set indexed.*<br />• `required` |
|  decline\_source | string | *DECLINE\_SOURCE\_RISK or DECLINE\_SOURCE\_PROCESSOR when declined.* |
|  outcome\_at | timestamp | *Time of the terminal or unknown outcome.* |
|  payment\_status | string | *open, succeeded or expired for the whole payment.*<br />• `required` |
|  truth\_is\_fraud | boolean | *is\_fraud of the earliest linked simulation-truth label.* |
|  truth\_scenario | string | *Scenario of that label; synthetic oracle, never a feature.* |
|  chargeback\_available\_at | timestamp | *Earliest availability of a linked chargeback.* |

## SLA Properties
