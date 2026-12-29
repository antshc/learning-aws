# Amazon SQS vs SNS vs EventBridge

| Service | Purpose | Communication model |
| --- | --- | --- |
| SQS (Simple Queue Service) | Buffer work for competing consumers | Pull-based queue |
| SNS (Simple Notification Service) | Broadcast messages to independent subscribers | Push-based pub/sub |
| EventBridge | Route events to targets based on matching rules | Event bus |

## SQS — Message queue

```mermaid
flowchart LR
    API[Order API] --> Q[SQS invoice queue]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q -. repeated failures .-> DLQ[Dead-letter queue]
```

- Consumers poll the queue and delete messages after successful processing. Lambda event source mappings handle polling automatically.
- Workers compete for messages; adding workers increases processing capacity.
- Standard queues support at-least-once delivery and best-effort ordering.
- FIFO queues support ordering within message groups and deduplication.
- Visibility timeout temporarily hides a received message while it is processed.
- Message retention is configurable up to 14 days; a DLQ isolates repeatedly failed messages.

**Example:** Generate invoices asynchronously without delaying order creation. Buffer traffic spikes and scale workers independently.

## SNS — Publish/subscribe

```mermaid
flowchart TD
    API[Order API] --> SNS[SNS OrderCreated topic]
    SNS --> Q1[SQS payment queue]
    SNS --> Q2[SQS inventory queue]
    SNS --> Q3[SQS notification queue]
    Q1 --> P[Payment worker]
    Q2 --> I[Inventory worker]
    Q3 --> N[Email worker]
```

- SNS pushes a copy of each matching message to subscribed endpoints.
- Targets include SQS, Lambda, HTTP/S and email, depending on topic type.
- Subscription filters can match message attributes or message body.
- SNS FIFO topics support ordering and deduplication for compatible subscriptions.
- SNS plus separate SQS queues provides durable, independently processed fan-out.

**Example:** Notify payment, inventory and email services of a new order. Each processes its own copy at its own rate.

## EventBridge — Event bus

```mermaid
flowchart TD
    API[Order API] --> BUS[EventBridge event bus]
    AWS[AWS services] --> BUS
    SAAS[SaaS integration] --> BUS
    BUS --> R1[Rule: OrderCreated]
    BUS --> R2[Rule: PaymentFailed]
    BUS --> R3[Rule: OrderShipped]
    R1 --> L[Lambda]
    R2 --> Q[SQS retry queue]
    R3 --> SF[Step Functions]
```

- Event patterns match event source, type and payload; one event can match multiple rules.
- Supports custom applications, AWS services, supported SaaS integrations and cross-account routing.
- Supports target delivery retries, DLQs and optional event archive/replay.
- No guaranteed ordering; add an SQS queue when a target needs durable work buffering.
- EventBridge Scheduler supports one-time or recurring target invocations.

**Example:** Route order events to fulfillment, failed payments to a retry queue and shipment events to a tracking workflow.

## Solution Architect exam

| Requirement | Choose |
| --- | --- |
| Background tasks, backpressure, competing workers | SQS |
| Ordered processing within a message group | SQS FIFO |
| Broadcast notifications | SNS |
| Reliable fan-out with independent buffering | SNS + SQS |
| Ordered fan-out to compatible subscriptions | SNS FIFO |
| Rule-based event routing, AWS/SaaS integrations | EventBridge |
| Event routing plus durable work buffering | EventBridge + SQS |
| Scheduled execution | EventBridge Scheduler |

**SNS vs EventBridge:** Both support filtering and fan-out. SNS centers on topic subscriptions; EventBridge centers on structured event patterns, rules and integration across event sources and targets.

**Delivery:** Design idempotent handlers. Retries and duplicates are possible; FIFO deduplication alone does not guarantee exactly-once business effects.

## Azure equivalents

| AWS | Approximate Azure equivalent |
| --- | --- |
| SQS | Service Bus Queue |
| SNS | Service Bus Topic |
| EventBridge | Event Grid |

## References

- [AWS messaging decision guide](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/sns-or-sqs-or-eventbridge.html)
- [AWS Prescriptive Guidance: messaging](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-integrating-microservices/messaging.html)
