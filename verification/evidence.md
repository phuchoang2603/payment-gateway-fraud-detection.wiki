# Verification acceptance

Verify the planned gateway and data workloads with new, reproducible runs. Source files, configuration and passing checks establish only their tested scope; each roadmap capability needs its own acceptance evidence.

## Gateway acceptance

*   Exercise checkout, risk decisions, simulated processing and persisted outcomes across the service boundaries.
*   Verify idempotent retries, changed-request conflicts, tenant isolation, fraud unavailability, unknown processor outcomes and recovery.
*   Verify opaque vault tokens, stable fingerprints, denied cross-integration/unauthorized resolution, encrypted fictional fixture storage and absence of tokens/fixtures in logs, events and Redis.
*   Exercise Redis hit, miss, expiry, eviction and outage against durable database idempotency; prove that none permits an extra processor effect or bypasses a changed-request conflict.
*   Replay recorded payment histories without repeating processor operations or webhook delivery.
*   Demonstrate signed webhook delivery and receiver deduplication when that workload is implemented.

Use the [functional requirements](payment-gateway#functional-requirements) and [non-functional targets](payment-gateway#non-functional-requirements) as the gateway acceptance contract. Record nominal and fault-injection results separately; a ten-minute load test is not evidence of the monthly availability objective. Later sharding must prove complete merchant-state placement, fenced migration/rollback and CDC continuity. Bank-file reconciliation and settlement verification are outside acceptance scope.

## Data and ML acceptance

*   Record dataset manifests, source/contract versions, pipeline runs and immutable input snapshots.
*   Validate event-time features, warmup, delayed-label cutoffs and offline/online parity.
*   Evaluate models with chronological holdouts; distinguish synthetic performance from real-world fraud performance.
*   Measure deployment, load and failure recovery using a stated workload, resources, duration and latency/error criteria.

For every result, record the revision, environment, commands, expected and observed outputs, and relevant failures. CI records checks and image builds; executed reports belong under `docs/verification/` with their workload. Follow the [roadmap](roadmap) for acceptance scope and the [CI workflow](https://github.com/phuchoang2603/realtime-credit-card-fraud-detection/blob/fb28c1b828a5124505714a21792009a37d308918/.github/workflows/ci.yml) for current checks.
