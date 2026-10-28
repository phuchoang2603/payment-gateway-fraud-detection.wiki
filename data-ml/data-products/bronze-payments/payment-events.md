# urn:datacontract:fraud:bronze-payment-events

## Info

*Raw delivered payment events for historical and recurring ingestion.*

*   **name:** Bronze payment-events
*   **version:** 3.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Preserve every delivery and its provenance. DP2 owns deduplication and business-quality validation.

### Purpose

Raw delivered payment events for historical and recurring ingestion.

### Limitations

Synthetic data only. Recurring batches may contain incomplete lifecycles. Label availability and as-of joins are enforced in DP2.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| bronze | custom | *REST catalog with OAuth2 catalog authentication and independently configured S3FileIO credentials. Read accepted snapshot pairs, never unvalidated latest state.*<br />• **environment:** prod<br />• **database:** lakehouse<br />• **host:** http://iceberg-catalog.data.svc.cluster.local:8181/api/catalog/v1<br />• **schema\_:** bronze |

## Schema

### payment\_events

*One delivered event; repeated and conflicting business identities are preserved for silver curation. Recurring batches may contain incomplete histories.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  event\_id | string | *Opaque event identity. Repeated deliveries retain this identity and identical content.*<br />• `required` |
|  payment\_id | string | *Payment aggregate identity within integration\_id.*<br />• `required` |
|  aggregate\_version | integer | *Consecutive authoritative transition number starting at one; delivery duplicates do not increment it.*<br />• `required` |
|  integration\_id | string | *Dedicated synthetic integration namespace; never share it with a real integration.*<br />• `required` |
|  occurred\_at | timestamp | *Business occurrence time in UTC at microsecond precision.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|  recorded\_at | timestamp | *Source recording time, at or after occurred\_at; not ingestion time.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|  schema\_version | integer | *Current physical event schema three includes immutable attempt scoring context.*<br />• `required` |
|  correlation\_id | string | *Correlation identity shared across one payment history.*<br />• `required` |
|  payment\_created | object | *Initial immutable checkout snapshot. Exactly one lifecycle payload is present per event.* |
|  ↳ merchant | object | *Integration-scoped merchant references.*<br />• `required` |
|   ↳ merchant\_id | string | *Gateway merchant identity.*<br />• `required` |
|   ↳ external\_seller\_id | string | *Integration seller identity.*<br />• `required` |
|  ↳ customer | object | *Integration-scoped customer references.*<br />• `required` |
|   ↳ customer\_id | string | *Gateway customer identity.*<br />• `required` |
|   ↳ external\_buyer\_id | string | *Integration buyer identity.*<br />• `required` |
|  ↳ snapshot | object | *Checkout facts captured at creation; raw personal and payment credentials are excluded.*<br />• `required` |
|   ↳ external\_order\_id | string | *Integration order reference.*<br />• `required` |
|   ↳ total | object | *Total in integer minor units; must equal the item sum.*<br />• `required` |
|    ↳ minor\_units | integer | *Nonnegative integer amount in currency minor units.*<br />• `required` |
|    ↳ currency | string | *Three-letter uppercase currency code shared by all items.*<br />• `required` |
|   ↳ items | array | *Nonempty checkout line items.*<br />• `required` |
|    ↳ items | object | *No description.*<br />• `required` |
|     ↳ product\_id | string | *Product reference.*<br />• `required` |
|     ↳ category | string | *Refurbished electronics product type, such as phone, laptop or accessory.*<br />• `required` |
|     ↳ condition | string | *Refurbished condition grade: excellent, good or fair.*<br />• `required` |
|     ↳ quantity | integer | *Positive item quantity.*<br />• `required` |
|     ↳ unit\_price | object | *Price for one item in checkout currency.*<br />• `required` |
|      ↳ minor\_units | integer | *Nonnegative integer amount in currency minor units.*<br />• `required` |
|      ↳ currency | string | *Three-letter uppercase currency code shared by all items.*<br />• `required` |
|   ↳ merchant\_account\_created\_at | timestamp | *Merchant account creation time.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|   ↳ customer\_account\_created\_at | timestamp | *Customer account creation time.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|   ↳ shipping | object | *Coarse shipping geography and synthetic address fingerprint.*<br />• `required` |
|    ↳ country | string | *Shipping country code.*<br />• `required` |
|    ↳ region | string | *Shipping region.*<br />• `required` |
|    ↳ postal\_code | string | *Shipping postal code.*<br />• `required` |
|    ↳ address\_fingerprint | string | *Normalized keyed synthetic address fingerprint; no street lines.*<br />• `required` |
|  attempt\_started | object | *Starts a new nonconcurrent attempt on an open payment.* |
|  ↳ attempt\_id | string | *Attempt identity unique within this payment.*<br />• `required` |
|  ↳ signals | object | *Runtime observations; unavailable optional signals remain null.*<br />• `required` |
|   ↳ attempted\_at | timestamp | *Attempt occurrence time.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|   ↳ payment\_method | object | *Method category and keyed synthetic token fingerprint.*<br />• `required` |
|    ↳ type | string | *Payment method category.*<br />• `required` |
|    ↳ fingerprint | string | *Synthetic method fingerprint; never raw credentials.*<br />• `required` |
|   ↳ device\_fingerprint | string | *Observed synthetic device fingerprint.* |
|   ↳ ip\_country | string | *Resolved IP country if available.* |
|   ↳ ip\_network\_fingerprint | string | *Keyed network fingerprint; never raw IP.* |
|   ↳ user\_agent\_family | string | *Optional observed browser family.*<br />• **customProperties:** \[{'property': 'sinceSchemaVersion', 'value': 2}] |
|  ↳ context | object | *Immutable scoring context matching PaymentCreated and the Fraud request.*<br />• `required` |
|   ↳ merchant | object | *Integration-scoped merchant references.*<br />• `required` |
|    ↳ merchant\_id | string | *Gateway merchant identity.*<br />• `required` |
|    ↳ external\_seller\_id | string | *Integration seller identity.*<br />• `required` |
|   ↳ customer | object | *Integration-scoped customer references.*<br />• `required` |
|    ↳ customer\_id | string | *Gateway customer identity.*<br />• `required` |
|    ↳ external\_buyer\_id | string | *Integration buyer identity.*<br />• `required` |
|   ↳ snapshot | object | *Checkout facts captured at creation; raw personal and payment credentials are excluded.*<br />• `required` |
|    ↳ external\_order\_id | string | *Integration order reference.*<br />• `required` |
|    ↳ total | object | *Total in integer minor units; must equal the item sum.*<br />• `required` |
|     ↳ minor\_units | integer | *Nonnegative integer amount in currency minor units.*<br />• `required` |
|     ↳ currency | string | *Three-letter uppercase currency code shared by all items.*<br />• `required` |
|    ↳ items | array | *Nonempty checkout line items.*<br />• `required` |
|     ↳ items | object | *No description.*<br />• `required` |
|      ↳ product\_id | string | *Product reference.*<br />• `required` |
|      ↳ category | string | *Refurbished electronics product type, such as phone, laptop or accessory.*<br />• `required` |
|      ↳ condition | string | *Refurbished condition grade: excellent, good or fair.*<br />• `required` |
|      ↳ quantity | integer | *Positive item quantity.*<br />• `required` |
|      ↳ unit\_price | object | *Price for one item in checkout currency.*<br />• `required` |
|       ↳ minor\_units | integer | *Nonnegative integer amount in currency minor units.*<br />• `required` |
|       ↳ currency | string | *Three-letter uppercase currency code shared by all items.*<br />• `required` |
|    ↳ merchant\_account\_created\_at | timestamp | *Merchant account creation time.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|    ↳ customer\_account\_created\_at | timestamp | *Customer account creation time.*<br />• **logicalTypeOptions:** {'timezone': True, 'defaultTimezone': 'UTC'}<br />• `required` |
|    ↳ shipping | object | *Coarse shipping geography and synthetic address fingerprint.*<br />• `required` |
|     ↳ country | string | *Shipping country code.*<br />• `required` |
|     ↳ region | string | *Shipping region.*<br />• `required` |
|     ↳ postal\_code | string | *Shipping postal code.*<br />• `required` |
|     ↳ address\_fingerprint | string | *Normalized keyed synthetic address fingerprint; no street lines.*<br />• `required` |
|  risk\_decision\_recorded | object | *Exactly one assessment for the active attempt before any processor request.* |
|  ↳ attempt\_id | string | *Active attempt identity.*<br />• `required` |
|  ↳ assessment | object | *Decision evidence. Optional model and feature versions are absent for rules-only decisions.*<br />• `required` |
|   ↳ outcome | string | *RISK\_OUTCOME\_APPROVE or RISK\_OUTCOME\_DECLINE.*<br />• `required` |
|   ↳ reason\_codes | array | *Nonempty policy reason codes.*<br />• `required` |
|    ↳ items | string | *No description.*<br />• `required` |
|   ↳ policy\_version | string | *Evaluated policy version.*<br />• `required` |
|   ↳ model\_version | string | *Evaluated model version if a model was used.* |
|   ↳ feature\_set\_version | string | *Evaluated feature-set version if features were used.* |
|   ↳ risk\_score | number | *Optional model risk score.* |
|  processor\_operation\_requested | object | *Processor authorization request after risk approval.* |
|  ↳ attempt\_id | string | *Active approved attempt identity.*<br />• `required` |
|  ↳ operation\_key | string | *Idempotent processor operation identity.*<br />• `required` |
|  processor\_outcome\_unknown | object | *Pending processor result; only processor decline or success can resolve it.* |
|  ↳ attempt\_id | string | *Active requested attempt identity.*<br />• `required` |
|  attempt\_declined | object | *Risk or processor decline that permits a subsequent attempt.* |
|  ↳ attempt\_id | string | *Active declined attempt identity.*<br />• `required` |
|  ↳ source | string | *DECLINE\_SOURCE\_RISK or DECLINE\_SOURCE\_PROCESSOR.*<br />• `required` |
|  ↳ reason | string | *Decline reason.*<br />• `required` |
|  payment\_succeeded | object | *Terminal successful processor result.* |
|  ↳ attempt\_id | string | *Successful requested attempt identity.*<br />• `required` |
|  ↳ processor\_reference | string | *Synthetic processor result reference.*<br />• `required` |
|  payment\_expired | object | *Terminal expiry with no pending processor result.* |
|  ↳ \_present | boolean | *True marker for the otherwise empty expiry payload.*<br />• `required` |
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
