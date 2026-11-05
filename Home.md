# Payment Gateway and Real-Time Fraud Detection

A payment gateway for a refurbished-electronics marketplace, connecting checkout, fraud decisions and the data used to train and investigate them.

## Domain

The marketplace owns buyers, sellers, orders and inventory. The gateway owns checkout sessions, payment attempts, fraud assessments, simulated processing and signed outcome webhooks. Each payment can have multiple attempts; their lifecycle events feed the lakehouse, streaming features and model training. Cards and fraud labels are synthetic.

[Gateway architecture](architecture) · [Data pipelines](orchestration-governance) · [Feature store](feature-store)

## Data problems

The source combines a hot merchant receiving roughly half of purchases with millions of customer, card and device identities. It includes about 2% duplicate exports and a v2→v3 schema change that adds fraud-assessment fields. Live traffic adds late arrivals and Kafka redelivery. Chargebacks arrive 7–21 days after successful fraudulent attempts, so features and labels must be joined using their availability times. [Offline processing](offline) and [streaming/replay](online) handle these cases.

## Schema

| Entity | Key / relationship | Contents |
|---|---|---|
| Payment | `(integration_id, payment_id)` | Checkout snapshot and lifecycle |
| Attempt | `(integration_id, payment_id, attempt_id)` | Customer, merchant, amount, device, network and payment-method context |
| Event | `event_id`; linked to a payment and, where applicable, an attempt | Versioned lifecycle observations |
| Fraud label | Linked attempt and label source | Fraud outcome with separate availability time |
| Feature snapshot | Integration, customer or payment-method key, timestamp | Daily and streaming history used for scoring |

Wire schemas: [payments](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/864038f0f62de79a2c845c52ecabb4fe8f660c8b/contracts/payments/v1) · [fraud](https://github.com/phuchoang2603/payment-gateway-fraud-detection/blob/864038f0f62de79a2c845c52ecabb4fe8f660c8b/contracts/fraud/v1). Data contracts: [events](historical-payments-payment-events) · [labels](historical-payments-fraud-labels). Physical tables and relationships: [storage schemas](storage#schemas-and-naming).
