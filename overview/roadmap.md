# Roadmap

Status of each capability, grouped like the course rubric. **Done** means implemented and exercised with recorded results on the linked page; **in progress** means implementation is under review; **planned** means designed but not built. Course tools are replaced by platform equivalents where noted (Argo Workflows for Airflow, OpenMetadata for DataHub, Kubeflow Model Registry for MLflow, GitHub Actions for Jenkins).

The active plan is the OpenSpec change [`rebuild-generation-to-silver`](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/3d5f919c4b0a1d72dd827c1677093053e49cb137/openspec/changes/rebuild-generation-to-silver/proposal.md).

## Data platform

| Area | Capability | Page | Status |
|---|---|---|---|
| Engineering fundamentals | Multi-stage Docker images and size comparison | [Docker images](docker) | Images done; size comparison planned |
| Offline generator | Skew, schema evolution, duplicates; ≥ 100 GB stored for Bronze ingestion | [Offline generator](offline-generator) | Done (v19: 133.5 GB) |
| Online generator | Late arrivals and streaming duplicates | [Online generator](online-generator) | In progress |
| Spark jobs | Baseline, skew, schema evolution, duplicates, integrated into pipelines | [Offline pipeline](offline-pipeline) | In progress |
| Flink jobs | Baseline, late arrivals, duplicates, windows | [Online pipeline](online-pipeline) | Windows done; late/duplicate handling in progress |
| Storage | Lakehouse compaction, partitioning, Z-order; warehouse indexing | [Storage](storage) | Planned |
| Orchestration | DP1 (raw → Bronze), DP2 (Bronze → Silver/Gold), DP3 (offline features), each with ingest and validate stages | [Orchestration and governance](orchestration-governance) | DP1/DP2 in progress; DP3 planned |
| Governance | Lineage and validation for DP1–DP3 in the catalog | [Orchestration and governance](orchestration-governance) | In progress |
| Schemas | SCD2 dimensions, `feat_` tables with `event_timestamp`/`created`, naming conventions, relationships | [Offline pipeline](offline-pipeline) | Planned |

## ML platform

| Area | Capability | Page | Status |
|---|---|---|---|
| Feature store | Streaming features to online and offline stores, incremental materialization, TTL | [Feature store](feature-store) | Online writer done (shadow); offline and materialization planned |
| Generator | Data drift and a label table joinable with features | [Offline generator](offline-generator) | Labels done; drift planned |
| Model | Notebook baseline from the offline store, training pipeline, distributed training | [Training](training) | Planned |
| Versioning | Model registry and incremental data versions | [Training](training) | Planned |
| Serving | Feature-retrieval API, KServe inference, rolling update, autoscaling, A/B traffic split | [Serving](serving) | Planned |
| Drift | Periodic drift comparison and retraining trigger | [Training](training) | Planned |

## LLM and agent platform

| Area | Capability | Page | Status |
|---|---|---|---|
| Agents | Inference platform, agent gateway, registry, RAG pipeline, MCP tools, coordinator agent | [Agents](agents) | Planned |

## Delivery and operations

| Area | Capability | Page | Status |
|---|---|---|---|
| Verification | Coverage, equivalence partitioning and boundary values, mutation testing (> 80% on changed code), property-based tests, load tests | [CI](ci) | Partial |
| CI/CD | Test, build and deploy for services and pipelines | [CI](ci), [CD](cd) | Done for services and generator; pipelines in progress |
| Routing | Gateway in front of services, HTTPS | [Security](security) | Done for Edge |
| Infrastructure as code | Cluster and cloud provisioning, configuration | [Infrastructure](infra) | Done (platform repository) |
| Observability | Metrics, logs and traces for services | [Observability](observability) | Done for Go services |
| Security | Central secrets, service-to-service authorization | [Security](security) | Done |

## Limits

*   Synthetic data cannot establish real-world fraud-model quality. Unlabelled drift measures distribution change, not accuracy.
*   Real card custody, live processor connectivity, settlement, payouts and FX are out of scope. The gateway demonstrates PCI-oriented boundaries with synthetic data, not compliance.
