# Security and secrets

## Central secret delivery

Doppler → External Secrets → Kubernetes Secret → workload `secretKeyRef`. Credentials stay in Doppler; endpoints, bucket names and other nonsecret settings stay in [chart values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts).

| Configuration | Source |
|---|---|
| `gateway-doppler` store, project `payment-gateway-fraud-detection`, configs `dev` / `prd` | Platform-owned `ClusterSecretStore` in [`talos-proxmox` external-secrets](https://github.com/phuchoang2603/talos-proxmox/tree/main/terraform/platform), authenticating with `kube-system/gateway-doppler-token` |
| Database, Redis, encryption, integration and object-storage key mappings | [Gateway ExternalSecrets](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/payment-gateway/templates/external-secrets.yaml), [database secrets](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/payment-gateway/templates/database-external-secrets.yaml), [service values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/payment-gateway/values.yaml) |
| LLM/RAG client keys and backing-service credentials | [LLM chart](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/llm-platform), [RAG chart](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/rag-pipeline) |

The platform provisions the `gateway-doppler` store and its `kube-system/gateway-doppler-token` from a read-only token for the environment; this repo consumes the store and no longer bootstraps a token. The store restricts eligible namespaces. After rotation, restart affected workloads so environment variables refresh, using a new Edge Rollout revision when its environment changes.

One storage identity per environment serves the generator, Flink, lakehouse and metadata jobs. Prod uses GCS HMAC keys for the shared bucket; `datasets/`, `runs/` and `lakehouse/` prefixes are conventions, not authorization boundaries.

On 2026-11-04, all 20 gateway ExternalSecrets reported `SecretSynced`, `Ready=True`. Argo CD shows `edge-secrets` Synced/Healthy with “secret synced”; the capture displays metadata and readiness, without credential values.

![Production ExternalSecret readiness in Argo CD](https://raw.githubusercontent.com/wiki/phuchoang2603/payment-gateway-fraud-detection/deployment/images/external-secret-ready-2026-11-04.png)

## Access boundaries

*   [Istio policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/payment-gateway/templates/mesh.yaml) enforce strict mTLS and service-account authorization. Vault admits Edge on port 8000 and processor resolution on 8001.
*   [Network policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/payment-gateway/templates/network-policy.yaml) restrict pod traffic; [database policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/9e6b6409cbb71cf7faecea87f31cfd7daf4b4ea0/infra/charts/payment-gateway/templates/database-network-policy.yaml) isolate database access.
*   Each service owns a database with separate migration/runtime roles; Payments CDC has a replication identity.

The allowed/denied service-account test and its access-log proof are maintained in [Networking](networking#where-encryption-terminates), alongside the public TLS and ingress boundaries.

Card data is synthetic. The vault encrypts fictional fixtures and issues opaque tokens; raw card data stays out of logs, events, Fraud, Redis and the lake. This demonstrates PCI DSS-oriented isolation, not compliance.

## Gateway access controls

Hosted checkout uses session-bound credentials; internal merchant calls use integration API keys hashed with SHA-256.

| Surface | Authentication and policy |
|---|---|
| Models, MCP tools and agents | agentgateway: per-client API keys, rate/token limits and mesh-only backend access; checks in [gateway and Jev policy](gateway-and-jev-policy#checks-on-dev) |
| Grafana and other platform UIs | Platform-owned access configuration in [`talos-proxmox/apps`](https://github.com/phuchoang2603/talos-proxmox/tree/main/apps) |

## Limits

*   The agentgateway rate limit is checked on dev for the model, knowledge and MCP routes. The Feast feature server has no gateway route or rate limit; only in-cluster callers reach it.
*   The knowledge Web API has no public HTTPS hostname; it is reachable only through the internal gateway ([networking](networking#internal-api-and-data-endpoints)).
*   Alertmanager routes to `blackhole`, so alerts are visible but not delivered ([observability](observability#dashboards-and-alerts)).
