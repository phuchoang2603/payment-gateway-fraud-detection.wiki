# urn:datacontract:fraud:marts-fact-merchant-day

## Info

*One row per integration, merchant and UTC start day, with attempt, outcome, amount and label counts and their rates.*

*   **name:** Merchant day fact
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Use for dashboards and network-wide daily KPIs. Each rate states its denominator and is null when the denominator is zero. Treat chargeback\_rate as provisional while chargeback\_window\_complete is false.

### Purpose

One row per integration, merchant and UTC start day, with attempt, outcome, amount and label counts and their rates.

### Limitations

Synthetic data only. truth\_\* columns aggregate a synthetic oracle.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Native MergeTree table in the ClickHouse marts database. The rule placeholder {object} stands for the table and {table:name} for another table of the same build.*<br />• **environment:** dev<br />• **database:** marts<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### fact\_merchant\_day

*One row per (integration\_id, merchant\_id, day); ordered by (integration\_id, day, merchant\_id).*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  integration\_id | string | *Integration namespace.*<br />• `required` |
|  merchant\_id | string | *Gateway merchant identity.*<br />• `required` |
|  day | date | *UTC day of started\_at.*<br />• `required` |
|  attempts | integer | *Attempts started on the day.*<br />• `required` |
|  decided | integer | *Attempts that succeeded or were declined.*<br />• `required` |
|  succeeded | integer | *Attempts that succeeded.*<br />• `required` |
|  risk\_declined | integer | *Attempts declined by the risk policy.*<br />• `required` |
|  processor\_declined | integer | *Attempts declined for any other source.*<br />• `required` |
|  amount\_attempted\_minor | integer | *Sum of amount\_minor over attempts.*<br />• `required` |
|  amount\_succeeded\_minor | integer | *Sum of amount\_minor over succeeded attempts.*<br />• `required` |
|  distinct\_customers | integer | *Distinct customers with an attempt on the day.*<br />• `required` |
|  truth\_labelled | integer | *Attempts with a simulation-truth label.*<br />• `required` |
|  truth\_fraud | integer | *Attempts whose simulation-truth label is fraud.*<br />• `required` |
|  chargebacks | integer | *Attempts with a linked chargeback.*<br />• `required` |
|  approval\_rate | number | *succeeded / decided; null when decided is 0.* |
|  risk\_decline\_rate | number | *risk\_declined / decided; null when decided is 0.* |
|  truth\_fraud\_rate | number | *truth\_fraud / truth\_labelled; null when truth\_labelled is 0.* |
|  chargeback\_rate | number | *chargebacks / succeeded; null when succeeded is 0.* |
|  chargeback\_window\_complete | boolean | *True when day plus 21 days, the longest chargeback delay, is at or before the Silver commit day.*<br />• `required` |

## SLA Properties
