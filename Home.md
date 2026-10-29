# Payment Gateway and Real-Time Fraud Detection

An ecommerce payment gateway with real-time fraud decisioning, and the data, ML and agent platform built on its events. Edit these pages in the repository's `docs/` folder; changes publish to the wiki from `main`. Contributor setup is in [CONTRIBUTING.md](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/main/CONTRIBUTING.md).

## Overview

*   [Proposal](proposal): domain, entities and events, data problems, AI problem, requirements
*   [Architecture](architecture): deployable units and deployment view
*   [Roadmap](roadmap): status by rubric area

## Payment gateway

*   [Architecture](architecture), [flows](flows), [conventions](conventions), [Docker images](docker)

## Data

*   Offline: [generator](offline-generator), [pipeline](offline-pipeline)
*   Online: [generator](online-generator), [pipeline](online-pipeline)
*   [Storage](storage), [orchestration and governance](orchestration-governance)

## ML

*   [Feature store](feature-store), [training](training), [serving](serving), [background](background)

## LLM

*   [Agents](agents)

## Deployment

*   [CI](ci), [CD](cd), [infrastructure](infra), [security](security), [observability](observability)
