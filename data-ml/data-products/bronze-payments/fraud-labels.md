# urn:datacontract:fraud:bronze-fraud-labels

## Info

*Separately delivered simulation truth and delayed chargebacks for historical and recurring payment deliveries.*

*   **name:** Bronze fraud-labels
*   **version:** 2.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Join labels to payment attempts only after label\_available\_at. DP2 validates linkage and maturity using referenced payment history.

### Purpose

Separately delivered simulation truth and delayed chargebacks for historical and recurring payment deliveries.

### Limitations

Synthetic data only. Scenario truth and future outcomes must never become decision inputs. Labels may only be used after label\_available\_at.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| bronze | custom | *REST catalog with OAuth2 catalog authentication and independently configured S3FileIO credentials. Read accepted snapshot pairs, never unvalidated latest state.*<br />• **environment:** prod<br />• **database:** lakehouse<br />• **host:** http://iceberg-catalog.data.svc.cluster.local:8181/api/catalog/v1<br />• **schema\_:** bronze |

## Schema

### fraud\_labels

*Separate synthetic attempt truth and delayed chargebacks. Never join future labels into features.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Same dedicated synthetic namespace as the referenced payment.*<br />• `required` |
|  payment\_id | string | *Referenced payment aggregate identity.*<br />• `required` |
|  attempt\_id | string | *Referenced started attempt identity.*<br />• `required` |
|  is\_fraud | boolean | *Fraud truth according to this source; friendly-fraud chargebacks may differ from simulation truth.*<br />• `required` |
|  occurred\_at | timestamp | *Time of the labeled business occurrence.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|  label\_available\_at | timestamp | *Earliest time this label may be used by training or evaluation.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|  source | string | *LABEL\_SOURCE\_SIMULATION\_TRUTH or LABEL\_SOURCE\_CHARGEBACK.*<br />• `required` |
|  scenario | string | *Synthetic generating scenario on simulation truth only; excluded from features.* |
|  \_source\_dataset\_version | string | *Immutable source dataset version, independent of contract and product versions.*<br />• `required` |
|  \_source\_manifest\_sha256 | string | *SHA-256 of exact completed source manifest bytes.*<br />• `required` |
|  \_source\_file | string | *Exact manifest-selected input object URI.*<br />• `required` |
|  \_ingestion\_run\_id | string | *Stable logical ingestion identity, reused after driver retries.*<br />• `required` |
|  \_ingested\_at | timestamp | *Stable UTC microsecond ingestion time, distinct from source recorded\_at.*<br />• `required` |
|  \_source\_epoch | string | *Immutable landing epoch; null for historical exports.* |
|  \_source\_batch | string | *Exact completion-manifest key for this source file; null for historical exports.* |
|  \_transport | object | *Original Kafka envelope, including ordered headers; null for historical sources.* |
|  ↳ topic | string | *No description.*<br />• `required` |
|  ↳ partition | integer | *No description.*<br />• `required` |
|  ↳ offset | integer | *No description.*<br />• `required` |
|  ↳ timestamp | timestamp | *No description.* |
|  ↳ key | string | *No description.* |
|  ↳ value | string | *No description.*<br />• `required` |
|  ↳ headers | array | *No description.* |
|   ↳ items | object | *No description.* |
|    ↳ key | string | *No description.*<br />• `required` |
|    ↳ value | string | *No description.* |

## SLA Properties
