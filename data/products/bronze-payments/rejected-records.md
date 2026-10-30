# urn:datacontract:fraud:bronze-rejected-records

## Info

*Kafka records that could not be decoded as their protobuf message, kept with their raw bytes so they can be replayed or investigated.*

*   **name:** Bronze rejected Kafka records
*   **version:** 1.0.0
*   **status:** active
*   **team:** Fraud data platform

## Terms of Use

### Usage

Count rejected records per run and per topic. A record is rejected once; its offset is committed with the accepted rows of its run.

### Purpose

Kafka records that could not be decoded as their protobuf message, kept with their raw bytes so they can be replayed or investigated.

### Limitations

Historical files are never rejected here; an unreadable historical file fails its Bronze run.

## Servers

| Name | Type | Attributes |
| ---- | ---- | ---------- |
| clickhouse | clickhouse | *Iceberg table rejected\_records in schema bronze, read through the ClickHouse lakehouse database. The rule placeholder {object} stands for the fully qualified table.*<br />• **environment:** dev<br />• **database:** lakehouse<br />• **host:** clickhouse.data.svc.cluster.local<br />• **port:** 8123 |

## Schema

### rejected\_records

*One row per Kafka record that failed protobuf decoding.*

| Field | Type | Attributes |
| ----- | ---- | ---------- |
|  \_kafka\_topic | string | *Topic the record was read from.*<br />• `required` |
|  \_kafka\_partition | integer | *Kafka partition.*<br />• `required` |
|  \_kafka\_offset | integer | *Kafka offset.*<br />• `required` |
|  \_kafka\_timestamp | timestamp | *Kafka record timestamp.* |
|  record\_key | string | *Raw Kafka key bytes.* |
|  record\_value | string | *Raw Kafka value bytes.* |
|  error | string | *Decoding failure reason.*<br />• `required` |
|  \_ingested\_at | timestamp | *Time the Bronze run wrote the row.*<br />• `required` |
|  \_run\_id | string | *Bronze run that wrote the row.*<br />• `required` |

## SLA Properties
