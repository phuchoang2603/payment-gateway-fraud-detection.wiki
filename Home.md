# Payment Gateway and Real-Time Fraud Detection

Documentation for the ecommerce payment gateway, fraud API and data/ML platform. The marketplace owns customers, sellers, orders and inventory; the gateway owns checkout, payment execution and risk decisions.

## Start here

- [Architecture](Architecture): current foundation, target services, boundaries and flows.
- [Roadmap](Roadmap): data-platform baseline, ML extension, tickets and acceptance requirements.
- [Local development](Local-development): environment setup and everyday commands.

## Build and verify

- [Service conventions](Service-conventions): service structure, contracts and lifecycle.
- [Verification](Verification): test design, commands, recorded results and evidence limitations.

## Operate

- [Deployment](Deployment): GitOps and application configuration.
- [CI and release](CI-and-release): affected checks and CI image builds.
- [Observability](Observability): metrics, logs and traces.

## Background

- [Research background](Research-background)
- [Historical experiments](Historical-experiments)

## Delivery and evidence

The data-platform baseline precedes final ML acceptance. Preserve its datasets, versions, benchmarks and regressions as later capabilities are added. A verified claim applies only to the scope supported by recorded execution evidence; planned services and historical demos are not proof of deployment.

Follow the [delivery board](https://github.com/users/phuchoang2603/projects/3) and [repository](https://github.com/phuchoang2603/realtime-credit-card-fraud-detection).

These pages were prepared from the current working tree, including uncommitted implementation changes. Source links target the repository's main branch and may not resolve until those changes are merged. The repository's `docs/` files remain the version-controlled source; update the corresponding wiki pages when publishing documentation changes.
