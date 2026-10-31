# urn:datacontract:fraud:gold-dim-customer

## Info

*SCD2 versions of each customer's observed profile, opened at the attempt where a tracked attribute changes.*

*   **name:** Gold customer dimension
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Join on integration\_id and customer\_id with valid\_from\_ts <= t and (valid\_to\_ts is null or t < valid\_to\_ts). The current version has valid\_to\_ts null and is\_current true.

### Purpose

SCD2 versions of each customer's observed profile, opened at the attempt where a tracked attribute changes.

### Limitations

Synthetic data only. The profile is observed from attempt\_started contexts, so a change is visible from the first attempt that carries it. Versions are rebuilt from Silver on every run.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table dim\_customer in schema gold, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### dim\_customer

*One row per customer profile version; valid\_to\_ts is exclusive.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  customer\_sk | string | *SHA-256 of integration\_id, customer\_id and valid\_from\_ts.*<br />• `required` |
|  integration\_id | string | *Integration namespace of the customer.*<br />• `required` |
|  customer\_id | string | *Gateway customer identity.*<br />• `required` |
|  version\_number | integer | *Version position for the customer, from 1.*<br />• `required` |
|  external\_buyer\_id | string | *Merchant-side buyer identity from the attempt context.* |
|  customer\_account\_created\_at | timestamp | *Account creation time from the checkout snapshot.* |
|  shipping\_country | string | *Shipping country of the checkout.* |
|  shipping\_region | string | *Shipping region of the checkout.* |
|  shipping\_postal\_code | string | *Shipping postal code of the checkout.* |
|  shipping\_address\_fingerprint | string | *Synthetic fingerprint of the shipping address.* |
|  familiar\_device\_fingerprints | array | *Sorted devices the customer used on at least two attempts in the 90 days up to and including the version's attempt.* |
|  profile\_hash | string | *SHA-256 over the JSON of the tracked attributes and an XOR fingerprint (xxhash64) of the familiar devices; it changes exactly when a version opens.*<br />• `required` |
|  valid\_from\_ts | timestamp | *started\_at of the attempt that opened the version.*<br />• `required` |
|  valid\_to\_ts | timestamp | *valid\_from\_ts of the next version; null for the current version.* |
|  is\_current | boolean | *True only for the version with valid\_to\_ts null.*<br />• `required` |
|  source\_payment\_id | string | *Payment of the attempt that opened the version.*<br />• `required` |
|  source\_attempt\_id | string | *Attempt that opened the version.*<br />• `required` |

## SLA Properties
