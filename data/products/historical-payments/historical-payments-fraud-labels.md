# urn:datacontract:fraud:historical-fraud-labels

## Info

*Separately delivered simulation truth and delayed chargebacks for the historical payment events.*

*   **name:** Historical synthetic fraud labels
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Join labels to payment attempts only after label\_available\_at. Validate together with the payment events they reference.

### Purpose

Separately delivered simulation truth and delayed chargebacks for the historical payment events.

### Limitations

Synthetic data only. Scenario truth and future outcomes must never become decision inputs. Labels may only be used after label\_available\_at.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| validation | duckdb | *Local tables or views named fraud\_labels and the referenced payment\_events, prepared by the producing or ingesting job. Override the database path with DATACONTRACT\_DUCKDB\_DATABASE.*<br />• **environment:** local<br />• **database:** validation.duckdb |

## Schema

### fraud\_labels

*Separate synthetic attempt truth and delayed chargebacks. Never join future labels into features.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Same dedicated synthetic namespace as the referenced payment.*<br />• `required` |
|  payment\_id | string | *Referenced payment aggregate identity.*<br />• `required` |
|  attempt\_id | string | *Referenced started attempt identity in the same integration and payment. Chargebacks reference an attempt that succeeded.*<br />• `required` |
|  is\_fraud | boolean | *Fraud truth according to this source; friendly-fraud chargebacks may differ from simulation truth.*<br />• `required` |
|  occurred\_at | timestamp | *Time of the labeled business occurrence.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|  label\_available\_at | timestamp | *Earliest time this label may be used by training or evaluation.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|  source | string | *LABEL\_SOURCE\_SIMULATION\_TRUTH or LABEL\_SOURCE\_CHARGEBACK.*<br />• `required` |
|  scenario | string | *Synthetic generating scenario on simulation truth only; excluded from features.* |

## SLA Properties
