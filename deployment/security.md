# Security and secrets

## Central secret delivery

Doppler → External Secrets → Kubernetes Secret → workload `secretKeyRef`. Credentials stay in Doppler; endpoints, bucket names and other nonsecret settings stay in [chart values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts).

| Configuration | Source |
|---|---|
| `gateway-doppler` store, project `payment-gateway-fraud-detection`, configs `dev` / `prd` | [SecretStore template](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/secret-store/templates/secret-store.yaml), [prod values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/secret-store/values-prod.yaml) |
| Database, Redis, encryption, integration and object-storage key mappings | [Gateway ExternalSecrets](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/payment-gateway/templates/external-secrets.yaml), [database secrets](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/payment-gateway/templates/database-external-secrets.yaml), [service values](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/payment-gateway/values.yaml) |
| LLM/RAG client keys and backing-service credentials | [LLM chart](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/llm-platform), [RAG chart](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/rag-pipeline) |

Bootstrap `payment-gateway/doppler-token` (`dopplerToken`) from a read-only token for the environment. The store restricts eligible namespaces. After rotation, restart affected workloads so environment variables refresh, using the [canary flow](cd#edge-progressive-delivery) for Edge.

One storage identity per environment serves the generator, Flink, lakehouse and metadata jobs. Prod uses GCS HMAC keys for the shared bucket; `datasets/`, `runs/` and `lakehouse/` prefixes are conventions, not authorization boundaries.

## Access boundaries

*   [Istio policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/payment-gateway/templates/mesh.yaml) enforce strict mTLS and service-account authorization. Vault admits Edge on port 8000 and processor resolution on 8001.
*   [Network policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/payment-gateway/templates/network-policy.yaml) restrict pod traffic; [database policies](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/5c882a20d8827df1c7f9bd29ef6f59e07ba4b378/infra/charts/payment-gateway/templates/database-network-policy.yaml) isolate database access.
*   Each service owns a database with separate migration/runtime roles; Payments CDC has a replication identity.
*   Public exposure and authentication are described in [routing and gateway](routing).

Card data is synthetic. The vault encrypts fictional fixtures and issues opaque tokens; raw card data stays out of logs, events, Fraud, Redis and the lake. This demonstrates PCI DSS-oriented isolation, not compliance.

## Verification

[Recorded gateway acceptance](ci#deployed-verification) covers synthetic tokenization, authenticated checkout and signed webhook delivery. Central secret delivery is configured in the linked manifests; a sanitized ExternalSecret readiness capture is still needed for the rubric's visual proof.
