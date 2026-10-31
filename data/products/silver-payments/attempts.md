# urn:datacontract:fraud:silver-attempts

## Info

*One row per payment attempt with its risk decision, outcome, payment status and lifecycle validity.*

*   **name:** Silver payment attempts
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Join labels and features on integration\_id, payment\_id and attempt\_id. Rows with lifecycle\_valid false are violations, not usable history.

### Purpose

One row per payment attempt with its risk decision, outcome, payment status and lifecycle validity.

### Limitations

Synthetic data only. Outcome pending means the processor result has not arrived in the source; it is not a negative label.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table attempts in schema silver, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### attempts

*One row per (integration\_id, payment\_id, attempt\_id).*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Integration namespace of the payment.*<br />• `required` |
|  payment\_id | string | *Payment aggregate identity.*<br />• `required` |
|  attempt\_id | string | *Attempt identity unique within the payment.*<br />• `required` |
|  payment\_day | date | *UTC day of the payment's first event. Every event of a payment occurs within its expiry, so a Silver run overwrites whole payment days.*<br />• `required` |
|  merchant\_id | string | *Gateway merchant identity from the AttemptStarted context.* |
|  customer\_id | string | *Gateway customer identity from the AttemptStarted context.* |
|  payment\_method\_type | string | *Payment method category.* |
|  payment\_method\_fingerprint | string | *Synthetic payment-method fingerprint from the AttemptStarted signals.* |
|  device\_fingerprint | string | *Observed synthetic device fingerprint.* |
|  amount\_minor | integer | *Checkout total in minor units* |
|  currency | string | *Checkout currency.* |
|  started\_at | timestamp | *AttemptStarted occurrence time.*<br />• `required` |
|  attempted\_at | timestamp | *Client attempt time from the signals.* |
|  risk\_outcome | string | *RISK\_OUTCOME\_APPROVE or RISK\_OUTCOME\_DECLINE when a decision exists.* |
|  risk\_reason\_codes | array | *Policy reason codes of the decision.* |
|  policy\_version | string | *Evaluated policy version.* |
|  model\_version | string | *Evaluated model version when a model was used.* |
|  feature\_set\_version | string | *Evaluated feature-set version when features were used.* |
|  risk\_score | number | *Optional model risk score.* |
|  assessment\_id | string | *Assessment identity; null in schema version two.* |
|  outcome | string | *succeeded*<br />• `required` |
|  decline\_source | string | *DECLINE\_SOURCE\_RISK or DECLINE\_SOURCE\_PROCESSOR when declined.* |
|  outcome\_at | timestamp | *Occurrence time of the terminal or unknown outcome event.* |
|  payment\_status | string | *open*<br />• `required` |
|  lifecycle\_valid | boolean | *False when the attempt has more than one start or terminal event*<br />• `required` |

## SLA Properties
