# Payment Gateway and Real-Time Fraud Detection

An ecommerce payment gateway with real-time fraud decisioning. A refurbished-electronics marketplace sends checkout snapshots to the gateway; the gateway owns hosted checkout, payment attempts, risk decisions, simulated processing and signed outcome webhooks, and the marketplace keeps buyers, sellers, orders and inventory. All card data is synthetic: an isolated vault simulator issues opaque tokens for allow-listed fictional cards.

The system has three layers on one shared Kubernetes platform: the payment gateway that produces authoritative payment events, a data platform that turns them and a reproducible synthetic history into curated tables and features, and an ML platform that trains and serves the fraud model. An LLM agent layer reads from both. The shared platform (Talos clusters, Argo CD, operators, the ClickHouse operator, OpenMetadata, Kubeflow, observability) is owned by [talos-proxmox](https://github.com/phuchoang2603/talos-proxmox/tree/main/docs/architecture); this repository owns the application workloads, their charts (including the Polaris catalog), contracts and pipelines. See [infrastructure](infra).

## Domain

### Data

*   **Payment events:** one lifecycle event per payment change, from the Payments ledger through outbox CDC (online) or the historical generator (offline). Contract: [payment events](historical-payments-payment-events); wire format: [`contracts/payments/v1`](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/fef06b72e607afe0a441f5905f0eb652b844e5a8/contracts/payments/v1).
*   **Fraud labels:** simulation truth and chargebacks per attempt, available later than the attempt. Contract: [fraud labels](historical-payments-fraud-labels).
*   **Attempt context:** customer, merchant, order, device, network and payment-method fingerprints carried on each attempt, curated into Silver attempts ([offline data](offline)).

### Data problems

| Problem | In this domain | Where |
|---|---|---|
| Skew | A hot marketplace merchant receives half of all purchases (`hot_merchant_share: 0.5`), on top of Zipf merchant and category popularity | [Offline data](offline) |
| Schema evolution | The fraud service starts recording `assessment_id` and `evidence_sha256` on risk decisions: events move from `schema_version` 2 to 3 on a configured date, and version-2 Parquet files physically lack those columns | [Offline data](offline) |
| Offline duplicates | About 2% of events are republished by the export with the same `event_id` and content but a later `recorded_at` | [Offline data](offline) |
| High cardinality | About 3 million customers, 3.9 million payment methods and 4.2 million devices in the full-scale source | [Offline data](offline) |
| Late arrivals | Store-and-forward clients submit attempts minutes after the client `attempted_at` | [Online data](online) |
| Streaming duplicates | Kafka redelivery and at-least-once CDC deliver the same event more than once | [Online data](online) |
| Delayed labels | Chargebacks arrive 7–21 days after a successful fraudulent attempt; absent chargebacks are unknown, not negative | [Offline data](offline) |

### AI problem

**ML:** predict, at decision time, whether a payment attempt is fraudulent. One training row is one attempt with features computed strictly before its attempt time: request features (amount, account age, IP and shipping country mismatch) and history features per customer and per payment method (attempt counts over 5 minutes, 1 hour and 24 hours, distinct devices over 24 hours; planned 7- and 30-day windows from the offline store). The target is simulation truth, evaluated against chargebacks available before the training cutoff. See [feature store](feature-store) and [training](training).

**LLM/agent:** a read-only fraud investigation agent that answers analyst questions about a payment by retrieving recorded events, labels, features and model scores, and calling the fraud model as a tool. It never sits in the payment decision path. See [agents](agents).

## Architecture

### Deployable units

| Unit | Role | Owned state | Status |
|---|---|---|---|
| Edge / hosted checkout | Go; integration authentication, merchant API, browser checkout | Bounded checkout access | Deployed |
| Vault simulator | Go; synthetic tokenization, processor-only fixture resolution | Token mappings, encrypted fixtures | Deployed |
| Payments | Go; sessions, attempts, versioned commands, recovery | Versioned rows, append-only ledger, idempotency, effect intents | Deployed |
| Processor simulator | Go; simulated sales with configurable latency and lost responses | Operation results | Deployed |
| Notifier | Go; signed, deduplicated webhooks with retries | Inbox, deliveries, retry state | Deployed |
| Fraud | Go; validates inputs, applies the rules policy, retrieves features in shadow mode | Policy and decision metadata, assessments | Deployed |
| Kafka, Debezium, Karapace | Outbox CDC, internal event transport, schema registry | Topics, registered schemas | Deployed |
| Historical generator | Python; per-day synthetic history to object storage | Immutable datasets v18 (dev), v19 (prod) | Deployed |
| Live simulator | Python; current-time gateway traffic and labels | None | Deployed, disabled |
| Data pipelines (DP1, `dp-pipeline`) | Spark on the Spark Operator: Bronze, then Silver, Gold features and ClickHouse marts; checks and lineage in OpenMetadata | Iceberg tables, ClickHouse marts, run reports | Running on prod (v19 backfill) |
| Flink streaming features, Feast writer and server | Python; window features to the online store | Checkpoints, Feast Redis | Deployed in dev (shadow) |
| Training, KServe, drift | Kubeflow, KServe | Models | Planned |
| LLM and agent platform | vLLM on KServe, agentgateway, kagent agents on Agent Substrate, RAG pipeline and knowledge API ([LLM agents](agents)) | Feast pgvector and Iceberg knowledge chunks, Langfuse | Deployed in dev; further agents planned |

### Deployment view

Solid arrows are synchronous calls or storage writes; dotted arrows are asynchronous events.

```mermaid
flowchart TB
    M["Marketplace"]
    B["Buyer browser"]
    subgraph gateway["payment-gateway namespace"]
        E["Edge / hosted checkout"]
        V["Vault simulator"]
        P["Payments"]
        R[("Redis idempotency")]
        PG[("Postgres per service")]
        F["Fraud"]
        X["Processor simulator"]
        C["Debezium CDC"]
        K[("Kafka")]
        N["Notifier"]
    end
    subgraph data["data namespace"]
        G["Historical generator"]
        L["Live simulator"]
        S3[("Object storage: datasets")]
        BR["Bronze / Silver Spark jobs"]
        IC[("Iceberg lakehouse via Polaris")]
        CH["ClickHouse"]
        OM["OpenMetadata"]
        FL["Flink window features"]
        FE["Feast writer and server"]
    end
    subgraph ml["ml namespace (planned)"]
        TR["Kubeflow training"]
        KS["KServe model"]
    end
    M -->|"checkout snapshot"| E
    B -->|"synthetic card"| E
    E -->|"tokenize"| V
    E -->|"session and attempt commands"| P
    P --> R
    P --> PG
    P -->|"risk decision"| F
    P <-->|"sale and status"| X
    X -->|"fixture resolution"| V
    PG -.->|"ledger WAL"| C
    C -.-> K
    K -.->|"outcomes"| N
    N -.->|"signed webhook"| M
    L -->|"gateway API traffic"| E
    G --> S3
    S3 --> BR
    K -.->|"Kafka mode"| BR
    BR --> IC
    IC --> CH
    CH -.->|"quality checks"| OM
    K -.-> FL
    FL -.-> FE
    F -->|"shadow feature lookup"| FE
    IC -->|"training data"| TR
    TR -->|"approved model"| KS
    F -.->|"planned scoring"| KS
```

Only Edge `/checkout/*` is publicly routed. Internal APIs are ClusterIP-only behind the Istio ambient mesh with service-account authorization; see [security](security). The marketplace context is in the [marketplace gateway note](https://github.com/phuchoang2603/refurbished-marketplace/blob/main/docs/ecommerce-fraud-gateway.md).

## Roadmap

Status of each capability, grouped like the course rubric. **Done** means implemented and exercised with recorded results on the linked page; **in progress** means implementation is under review; **planned** means designed but not built. Course tools are replaced by platform equivalents where noted (Argo Workflows for Airflow, OpenMetadata for DataHub, Kubeflow Model Registry for MLflow, GitHub Actions for Jenkins).

Open work is planned in [OpenSpec changes](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/fef06b72e607afe0a441f5905f0eb652b844e5a8/openspec/changes); finished changes are archived there.

### Data platform

| Area | Capability | Page | Status |
|---|---|---|---|
| Engineering fundamentals | Multi-stage Docker images and size comparison | [Docker images](docker) | Images done; size comparison planned |
| Offline generator | Skew, schema evolution, duplicates; ≥ 100 GB stored for Bronze ingestion | [Offline data](offline) | Done (v19: 133.5 GB) |
| Online generator | Late arrivals and streaming duplicates | [Online data](online) | Done; see [evidence](online#evidence) |
| Spark jobs | Baseline, skew, schema evolution, duplicates, integrated into pipelines | [Offline data](offline) | Running on prod v19; optimizations recorded from the backfill |
| Flink jobs | Baseline, late arrivals, duplicates, windows, dead-letter topic; output ends at the feature journal topic | [Online data](online) | Done except a Flink UI metrics-panel capture; see [evidence](online#evidence) |
| Storage | Lakehouse compaction, partitioning, Z-order; ClickHouse warehouse indexing (`ORDER BY`, skip indexes) | [Storage](storage) | Partitioning, write order and mart codecs done on v19; compaction, Z-order and mart `EXPLAIN` evidence after the backfill |
| Orchestration | DP1 (raw → Bronze), then `dp-pipeline`: Silver, then Gold and the marts side by side, each layer with ingest, validate and publish stages; unchanged stages skipped | [Orchestration and governance](orchestration-governance) | DP1 done; backfill through 2026-08-31 done, September–October running |
| Incremental curation | Silver and Gold take a day range and overwrite only those days, so the daily run and a backfill are the same job; CI checks daily runs against one backfill for both | [Offline data](offline) | Done; prod backfill month by month |
| Governance | Lineage and validation for DP1–DP3 in the catalog | [Orchestration and governance](orchestration-governance) | Done: source-to-marts lineage, 58 passing tests |
| Schemas | SCD2 dimensions, `feat_` tables with `event_timestamp`/`created`, naming conventions, relationships | [Offline data](offline) | Done |

### ML platform

| Area | Capability | Page | Status |
|---|---|---|---|
| Feature store | Streaming features to online and offline stores, incremental materialization, TTL | [Feature store](feature-store) | Planned: see the [build order](feature-store#build-order) |
| Generator | Data drift and a label table joinable with features | [Offline data](offline) | Labels done; drift planned |
| Model | Notebook baseline from the offline store, training pipeline, distributed training | [Training](training) | Planned |
| Versioning | Model registry and incremental data versions | [Training](training) | Planned |
| Serving | Feature-retrieval API, KServe inference, rolling update, autoscaling, A/B traffic split | [Serving](serving) | Planned |
| Drift | Periodic drift comparison and retraining trigger | [Training](training) | Planned |

### LLM and agent platform

| Area | Capability | Page | Status |
|---|---|---|---|
| Inference | Qwen3.5-4B (FP8) chat, Qwen3-Embedding and the d3-edge decision model on vLLM through KServe, one shared GPU | [Inference](inference) | Done on dev; [benchmark](benchmark) with FP8 KV cache kept |
| Agent gateway | One gateway for models, MCP tools and REST APIs: per-client keys, rate and token limits, PII masking, mesh-only access | [Agent gateway](gateway) | Done on dev |
| Agents | Global model config; the `coordinator` entry agent behind the A2A gateway with `evidence-agent` (knowledge tools) and `risk-agent` as sub-agents; sandboxed on Agent Substrate with warm start and KEDA-scaled workers; registry | [Agents](agents) | Done on dev; the risk agent's scoring tool planned |
| Retrieval | RAG pipeline into Iceberg and a Feast pgvector store, governed in OpenMetadata; Web API by id and MCP tools, autoscaled by KEDA | [RAG](rag) | Done on dev |
| Prompt management | Prompts managed and versioned in Langfuse (seeded from Git); agents read them at each model call | [Observability](llm-observability#prompts) | Done on dev |
| A/B tests | Prompt A/B tests per agent in Langfuse, compared per version; LLM-version tests on prod | [Observability](llm-observability#ab-tests) | Prompt tests done on dev; LLM versions planned for prod |
| Agent tracing | Agent traces from kagent to Langfuse, linked to prompt versions; LLM, gateway and API metrics in VictoriaMetrics with a Grafana dashboard | [Observability](llm-observability) | Done on dev |
| Decision model | Self-hosted d3-edge on vLLM on the shared GPU screening requests at the gateway | [Agent gateway](gateway#security-and-policy) | Done on dev |
| GPU scheduling | Kueue queueing for GPU training and serving workloads | [Agents](agents) | Planned |
| Model loading | Pinned revisions in the KServe local model cache, loaded with InstantTensor | [Inference](inference) | Done on dev |

### Delivery and operations

| Area | Capability | Page | Status |
|---|---|---|---|
| Verification | Coverage, equivalence partitioning and boundary values, mutation testing (> 80% on changed code), property-based tests, load tests | [CI](ci) | Partial |
| CI/CD | Test, build and deploy for services and pipelines | [CI](ci), [CD](cd) | Done |
| Routing | Gateway in front of services, HTTPS | [Security](security) | Done for Edge |
| Infrastructure as code | Cluster and cloud provisioning, configuration | [Infrastructure](infra) | Done (platform repository) |
| Observability | Metrics, logs and traces for services | [Observability](deployment-observability) | Done for Go services |
| Security | Central secrets, service-to-service authorization | [Security](security) | Done |

## Novel ideas

*   **Write-audit-publish on Iceberg branches, audited only where the run wrote.** Every layer writes to an `audit-<workflow>` branch, the contract's SQL rules run as native OpenMetadata tests against that branch's snapshot, and only a clean audit fast-forwards `main`. A consumer therefore never reads an unaudited row. The rules see only the range the audited commit records, through ClickHouse `additional_table_filters` and without rewriting the rule's SQL, so a check costs one month whatever the history behind it. See [range-scoped validation](orchestration-governance#range-scoped-validation).
*   **Resumable re-runs from snapshot lineage, with no state store.** Each Silver and Gold commit records its day range, the input snapshot IDs it read and the batch image in its Iceberg summary, and the marts record the same in `build_info`. Before a stage, a plan step compares these with what the run would write and skips the stage when they match. Re-running a failed month therefore resumes at the failed stage, and the record of what was built travels with the data. See [pipeline](offline#pipeline).

## Limits and scope

*   Synthetic data cannot establish real-world fraud-model quality. Unlabelled drift measures distribution change, not accuracy.
*   Real card custody, live processor connectivity, live money movement, settlement and reconciliation files, payouts and FX are out of scope. The gateway demonstrates PCI-oriented boundaries with synthetic data, not compliance.
