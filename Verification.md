# Verification strategy

This repository verifies behavior at the layer that owns it. The matrix below keeps the test suite small enough to run on every change while making the boundaries visible for review and coursework evidence.

## Test design matrix

| Behavior | Equivalence partitions and boundaries | Expected outcome | Owning layer | Evidence |
| --- | --- | --- | --- | --- |
| Fraud threshold | Probability `< 0.5`, `= 0.5`, `> 0.5` | Only values strictly greater than 0.5 are fraud | Prediction application | Parametrized API/unit output and coverage report |
| Compound amount rule | Amount `<= 100`/`> 100`; amount `<= 5x average`/`> 5x average`; average `= 0`/`> 0` | Block only when both high-value and anomalous predicates hold | Rule module | Parametrized rule tests and mutation report |
| Blocklists | Known/unknown customer and terminal IDs | Known blocked entities return 403; others continue | Rule module | API fixture tests |
| Feature alignment | Complete/reordered/missing model columns | Correct order is accepted; missing features fail clearly | Preprocessing adapter | Unit tests and contract fixture |
| API boundary | Valid request, malformed request, missing model, unexpected adapter error | Stable response schema/status; sanitized failures | HTTP adapter | In-process API tests with fixtures/mocks |
| Readiness/lifecycle | Ready, model missing, invalid config, graceful drain, drain deadline | Liveness stays available; readiness reflects service capability; shutdown is bounded | App factory/process | Lifecycle test output |
| Prediction repeatability | Bounded valid generated features and repeated calls | Same decision/probability within declared tolerance; inputs unchanged | Real model/application | Hypothesis report with artifact digest |

Tests should use equivalence partitions and boundary-value analysis explicitly in parameter names or IDs. Avoid Cartesian products when one case already proves a predicate. A mock may replace an external dependency, but the application decision and HTTP mapping under test must remain real.

## Verification tiers

Fast checks run on every affected change:

```bash
devenv shell -- bash -lc 'cd src/fraud-service && TESTING_MODE=true uv run --locked ruff check app tests tools'
devenv shell -- bash -lc 'cd src/fraud-service && TESTING_MODE=true uv run --locked ruff format --check app tests tools'
devenv shell -- bash -lc 'cd src/fraud-service && TESTING_MODE=true uv run --locked pytest --cov=app --cov-report=term-missing --cov-fail-under=90 tests'
devenv shell -- go test ./src/edge/...
```

The Python coverage scope is all executable application code under `src/fraud-service/app` (or its replacement package root if the service is rewritten). The required acceptance threshold is the unrounded statement ratio `covered / total > 0.90`. The current `--cov-fail-under=90` command accepts exactly 90%, so that edge still needs a strict check. Tests report unit/application and API categories separately. Tests, model binaries and third-party libraries are outside the production scope. Any production exclusion is listed with a reason.

Changed-code mutation runs use an explicit merge-base or previous revision. The locked Python 3.14 environment uses mutmut 3.8.0; a temporary compatibility fixture records both killed and surviving outcomes. Production runs report selected files/functions, generated mutants, killed/surviving mutants, equivalent exclusions and unresolved errors. The runner writes a JSON report and exits nonzero when the score is at or below 80% or any unresolved outcome remains. The score is `killed / (killed + survived)` for applicable evaluated mutants; an empty selection is `N/A`, and tool errors do not count as kills.

The repeatability property uses the bundled model artifact, records its digest and runtime versions, generates bounded valid feature vectors, checks repeated probabilities within a declared tolerance, checks the decision, and checks that the input is unchanged. This proves prediction determinism. Payment side-effect idempotency remains a later domain test.

## Evidence record

Keep commands, environment, results and limitations in this document, with evidence images in [`images/`](https://github.com/phuchoang2603/realtime-credit-card-fraud-detection/tree/main/docs/development/images). Retain detailed generated reports as CI artifacts and link the relevant run when available. A configured job is not proof of execution. Future screenshots should capture actual terminal/report output and identify the command and revision.

### Recorded service-conventions run (#30)

The recorded local run used source/base revision `2a563e771d79530826a6e2e8a29503d209503e94` plus the then-uncommitted working tree. These are historical results, not a fresh run for this documentation move or an immutable snapshot of that working tree.

Environment: locked `devenv` shell, Linux x86_64, Python 3.14.6, pytest 9.1.1, pytest-cov 7.1.0, mutmut 3.8.0, Hypothesis 6.168.0, scikit-learn 1.9.1 and Go 1.26.7.

Run the following Python commands from `src/fraud-service` inside the development shell. The linked PNGs are **rendered saved command output**, not terminal screenshots; they do not by themselves satisfy the coursework screenshot requirement.

| Check | Command | Recorded result | Output image |
| --- | --- | --- | --- |
| API fixtures, mocks and sanitized errors | `TESTING_MODE=true uv run --locked pytest -q tests/test_main.py` | 15 passed | [API output](assets/development/images/api-fixtures-capture.png) |
| Equivalence partitions and boundaries | `TESTING_MODE=true uv run --locked pytest -q tests/test_rules.py` | 25 passed | [Boundary output](assets/development/images/boundary-capture.png) |
| Application coverage | `TESTING_MODE=true uv run --locked pytest --cov=app --cov-report=json:coverage.json --cov-fail-under=90 tests` | 52 passed; 359/373 statements covered (96.25%) | [Coverage output](assets/development/images/coverage-capture.png) |
| Real-model repeatability | `TESTING_MODE=true uv run --locked pytest -q tests/test_prediction_property.py` | 2 passed | [Property output](assets/development/images/property-capture.png) |
| Scoped mutation | `TESTING_MODE=true uv run --locked python tools/run_mutation.py --base 2a563e771d79530826a6e2e8a29503d209503e94 --max-children 4 --report mutation-report.json` | 77 generated/evaluated, 77 killed; 0 survived/unresolved; 100% | [Mutation output](assets/development/images/mutation-capture.png) |
| Python lifecycle | `TESTING_MODE=true uv run --locked python tools/lifecycle_probe.py` | Readiness reached, active prediction drained after SIGTERM, held request exited at the one-second graceful deadline | Recorded result only |

The API tests use the `sample_legitimate_payload` pytest fixture, fake model and failure adapter while executing the real FastAPI routes and application service. Parametrized rule IDs identify equivalence partitions and boundary values.

The property run used `models/model.pkl`, SHA-256 `ac4a3e306fa7c552ac69537f14410f786b3637cb35c0efaf89c3754ba815b899`, through the legacy-artifact compatibility adapter. Hypothesis used bounded inputs, `max_examples=8` and `derandomize=True`; repeated probabilities used tolerance `1e-12`, with decision consistency and input preservation checks. This is prediction repeatability, not payment-side-effect idempotency.

The mutation run selected `app/application.py` and `app/utils/pre_prediction_checks.py`. Changed support modules excluded from mutation were `app/config.py`, `app/errors.py`, `app/main.py`, `app/model.py`, `app/utils/metrics_config.py` and `app/utils/tracing_config.py`. Selection is currently at file granularity within the runner's allowlist; the score applies only to those targets. The recorded run had zero no-test, timeout, suspicious, error or equivalent-exclusion outcomes. A temporary six-mutant compatibility fixture produced three killed and three surviving mutants on Python 3.14.6; that fixture was removed after the check.

Additional recorded checks, run from the repository root:

```bash
go test ./src/edge/...
(cd src/edge && GOWORK=off go test ./...)
helm lint infra/charts/fraud-service
helm template fraud-dev infra/charts/fraud-service --namespace payment-gateway
helm template fraud-prod infra/charts/fraud-service -f infra/charts/fraud-service/values-prod.yaml --namespace payment-gateway
```

Workspace/module tests and chart checks passed; both chart renders used `/ready` for readiness and `/health` for liveness. Actionlint and strict OpenSpec validation also passed in the recorded run. See the [operational contracts](https://github.com/phuchoang2603/realtime-credit-card-fraud-detection/tree/main/contracts/operations/v1) and [reusable Go Dockerfile](https://github.com/phuchoang2603/realtime-credit-card-fraud-detection/blob/main/infra/docker/go-service.Dockerfile) for implementation context. Docker builds belong to CI; no local image build or live cluster rollout is claimed. CrossHair remains optional.

## Deferred load evidence

The feature-retrieval API and drift API load evidence belongs to #56 and #62. The eventual Locust HTML report must record the request mix, dataset, warmup and measurement periods, concurrency/rate, resource limits, throughput, latency percentiles, errors and explicit SLO thresholds. Producing HTML alone does not establish an SLA. The operational edge skeleton is not a substitute for that deployed workload.

## Current baseline

The accepted scoped example runs 52 Python tests with a raw application statement ratio of 359/373 (96.25%) which exceeds the required 90% threshold. Importing `app.main` does not start a Prometheus listener or load the model; each application instance owns those resources through its lifecycle. The old 80% gate and import-time listener are historical context only.
