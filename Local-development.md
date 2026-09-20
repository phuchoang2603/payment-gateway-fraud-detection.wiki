# Local setup

Use standard CPython 3.14 throughout local development, CI, and Docker. From the repository root:

```bash
devenv shell
cd src/fraud-service
uv sync --locked --dev
```

Devenv provides Python, uv, language tooling, Helm, kubectl, OpenSpec, and Python formatting via treefmt. Dependency installation is explicit. Shell entry does not run lint, tests, model checks, Helm checks, or Nix formatting. The service environment is `src/fraud-service/.venv`.

Run checks from the service directory (using Nix-provided Ruff locally):

```bash
ruff check app tests tools
ruff format --check app tests tools
TESTING_MODE=true uv run --locked pytest --cov=app --cov-report=term-missing --cov-report=json:coverage.json --cov-fail-under=90 tests
TESTING_MODE=true uv run --locked pytest -q tests/test_prediction_property.py
TESTING_MODE=true uv run --locked python tools/lifecycle_probe.py
```

The changed-code mutation check requires an explicit merge base or previous revision:

```bash
TESTING_MODE=true uv run --locked python tools/run_mutation.py --base "$(git merge-base origin/main HEAD)" --max-children 4 --report mutation-report.json
```

From the repository root, the independent edge checks are:

```bash
go test ./src/edge/...
(cd src/edge && GOWORK=off go test ./...)
python -m json.tool contracts/operations/v1/fraud-prediction.json >/dev/null
helm lint infra/charts/fraud-service
helm template fraud-dev infra/charts/fraud-service --namespace payment-gateway >/tmp/fraud-dev.yaml
helm template fraud-prod infra/charts/fraud-service -f infra/charts/fraud-service/values-prod.yaml --namespace payment-gateway >/tmp/fraud-prod.yaml
```

The fraud and edge images are built independently by the matrix in the GitHub Actions release workflow. The edge uses the reusable [`go-service.Dockerfile`](https://github.com/phuchoang2603/realtime-credit-card-fraud-detection/blob/main/infra/docker/go-service.Dockerfile) with service-specific build arguments. Local Docker builds are not required; CI owns image builds, and local source checks do not claim an image or cluster rollout.

From the repository root, validate the existing chart without cluster access:

```bash
helm lint infra/charts/fraud-service
helm template test infra/charts/fraud-service --namespace payment-gateway
```

For an intentional dependency update, edit `src/fraud-service/pyproject.toml`, run `uv lock --project src/fraud-service`, and commit the manifest and lock together. Normal installs use `--locked` to reject drift.

The manual client is `src/fraud-service/tools/test_client.py`; run it against an explicitly chosen endpoint using `API_URL` (see the service README). Deployment instructions target the shared Talos clusters described in `docs/deployment/gitops.md`.

On NixOS, use the shell-provided `ruff` executable; PyPI binaries require a compatible Linux loader. CI uses `uv run --locked ruff` from the service lockfile. The strict coverage, mutation and property reports are collected in [verification evidence](Verification).
