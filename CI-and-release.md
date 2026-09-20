# CI / CD and Release

Automation workflows are divided into two clear GitHub Actions pipelines:

## CI (`.github/workflows/ci.yml`)

Runs on pull requests and pushes to `main` affecting a fraud service, edge service, operational contract, Helm chart, shared Go helper or verification/workflow file. A path filter selects the affected checks so unrelated documentation does not start mutation work.

- `lint-test` installs Python 3.14 dependencies from the lockfile, runs Ruff and pytest with an unrounded statement coverage gate strictly greater than 90% for `app`, and uploads the JSON report.
- `go-test` runs the edge tests in workspace and `GOWORK=off` module mode.
- `contract-check` parses versioned operational fixtures and runs their service consumer tests.
- `mutation` runs only for relevant Python changes, passes an explicit merge base to `tools/run_mutation.py`, enforces a strict score above 80% with no unresolved outcomes, and uploads its JSON accounting report; empty selections remain visible as `N/A`.
- `property` runs the bounded Hypothesis suite against the bundled model when inference code or its artifact/configuration changes.
- `chart` lints and renders both development and production fraud manifests and checks that readiness uses `/ready`.

## Release (`.github/workflows/release.yml`)

Runs on pushes to `main` affecting either service source, `infra/docker/**`, the Go workspace, or the release workflow itself. A matrix follows the reusable multi-image pattern from `../refurbished-marketplace`:

- The `fraud-service` entry preserves the existing GHCR package, `latest` and short-SHA tags, and builds with `infra/docker/fraud-service.Dockerfile` from the Python service context.
- The `edge` entry publishes an independent GHCR package using the repository-root context, `infra/docker/go-service.Dockerfile`, and service-specific `BUILD_PKG`, `BUILD_BIN` and `EXPOSE_PORT` arguments.
- Each matrix item logs in once, builds only its own context and pushes to GHCR. CI owns image builds; local verification does not build Docker images or claim a cluster rollout.
