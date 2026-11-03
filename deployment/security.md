# Security and secrets

## Central secret delivery

Doppler → External Secrets → Kubernetes Secret → workload `secretKeyRef`. Credentials stay in Doppler; endpoints, bucket names and other nonsecret settings stay in [chart values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts).

| Configuration | Source |
|---|---|
| `gateway-doppler` store, project `payment-gateway-fraud-detection`, configs `dev` / `prd` | [SecretStore template](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/secret-store/templates/secret-store.yaml), [prod values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/secret-store/values-prod.yaml) |
| Database, Redis, encryption, integration and object-storage key mappings | [Gateway ExternalSecrets](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/payment-gateway/templates/external-secrets.yaml), [database secrets](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/payment-gateway/templates/database-external-secrets.yaml), [service values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/payment-gateway/values.yaml) |
| LLM/RAG client keys and backing-service credentials | [LLM chart](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/llm-platform), [RAG chart](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/rag-pipeline) |

Bootstrap `payment-gateway/doppler-token` (`dopplerToken`) from a read-only token for the environment. The store restricts eligible namespaces. After rotation, restart affected workloads so environment variables refresh, using a new Edge Rollout revision when its environment changes.

One storage identity per environment serves the generator, Flink, lakehouse and metadata jobs. Prod uses GCS HMAC keys for the shared bucket; `datasets/`, `runs/` and `lakehouse/` prefixes are conventions, not authorization boundaries.

## Access boundaries

*   [Istio policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/payment-gateway/templates/mesh.yaml) enforce strict mTLS and service-account authorization. Vault admits Edge on port 8000 and processor resolution on 8001.
*   [Network policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/payment-gateway/templates/network-policy.yaml) restrict pod traffic; [database policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/055389aef673bd2a8d1909a1e69c76b030d08a6f/infra/charts/payment-gateway/templates/database-network-policy.yaml) isolate database access.
*   Each service owns a database with separate migration/runtime roles; Payments CDC has a replication identity.

Card data is synthetic. The vault encrypts fictional fixtures and issues opaque tokens; raw card data stays out of logs, events, Fraud, Redis and the lake. This demonstrates PCI DSS-oriented isolation, not compliance.

## Secret-delivery verification

Gateway acceptance on 2026-10-23 covers synthetic tokenization, authenticated checkout and signed webhook delivery. Central secret delivery is configured in the linked manifests; a sanitized ExternalSecret readiness capture is still needed for the rubric's visual proof.

## Gateway access controls

Hosted checkout uses session-bound credentials; internal merchant calls use integration API keys hashed with SHA-256.

| Surface | Authentication and policy |
|---|---|
| Models, MCP tools and agents | agentgateway: per-client API keys, rate/token limits and mesh-only backend access; dev checks returned 401 without a key and 20 × 429 in a 160-request burst |
| Grafana and other platform UIs | Platform-owned access configuration in [`talos-proxmox/apps`](https://github.com/phuchoang2603/talos-proxmox/tree/main/apps) |

UI access-control screenshots and a dedicated feature-API gateway rate-limit acceptance remain missing.
