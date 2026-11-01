# urn:datacontract:fraud:silver-payment-events

## Info

*One authoritative copy of each payment event for payments without conflicting deliveries.*

*   **name:** Silver payment events
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Read for lifecycle detail. Use silver.attempts for attempt-level analysis. Republished exports are collapsed here; the copy kept is the one with the earliest recorded\_at.

### Purpose

One authoritative copy of each payment event for payments without conflicting deliveries.

### Limitations

Synthetic data only. Payments whose deliveries conflict are excluded and listed in silver.rejected\_events.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table payment\_events in schema silver, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### payment\_events

*One row per distinct event\_id with the payments.v1.PaymentEvent business fields of the kept copy.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  event\_id | string | *Opaque event identity; unique within this table.*<br />• `required` |
|  payment\_id | string | *Payment aggregate identity within integration\_id.*<br />• `required` |
|  integration\_id | string | *Dedicated synthetic integration namespace.*<br />• `required` |
|  aggregate\_version | integer | *Authoritative transition number.*<br />• `required` |
|  occurred\_at | timestamp | *Business occurrence time in UTC.*<br />• `required` |
|  recorded\_at | timestamp | *Recording time of the kept copy*<br />• `required` |
|  schema\_version | integer | *Event schema version*<br />• `required` |
|  correlation\_id | string | *Correlation identity shared across one payment history.*<br />• `required` |
|  event\_hash | string | *SHA-256 over every business field except recorded\_at and provenance.*<br />• `required` |
|  payment\_created | object | *Checkout snapshot at creation.* |
|  attempt\_started | object | *Attempt start with signals and context.* |
|  risk\_decision\_recorded | object | *Risk assessment for the active attempt.* |
|  processor\_operation\_requested | object | *Processor request after approval.* |
|  processor\_outcome\_unknown | object | *Pending processor result.* |
|  attempt\_declined | object | *Risk or processor decline.* |
|  payment\_succeeded | object | *Terminal success.* |
|  payment\_expired | object | *Terminal expiry.* |
|  payload\_case | string | *The protobuf oneof member the event carries or null when it carries none.* |
|  \_source | string | *Source of the kept copy*<br />• `required` |
|  payment\_day | date | *UTC day of the payment's first event. Every event of a payment occurs within its expiry, so a Silver run overwrites whole payment days.*<br />• `required` |

## SLA Properties
