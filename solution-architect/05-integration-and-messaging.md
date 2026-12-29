# 5. Integration and messaging

**Goal:** Choose synchronous APIs, queues, event buses and workflows according to business coupling, reliability and processing requirements.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| Synchronous communication | A caller waits for a response before continuing. This makes request outcomes immediately available but couples latency and availability to downstream dependencies. | Checkout calls a tax calculation API. |
| Asynchronous communication | The producer submits work or publishes an event and continues without waiting for processing. This reduces temporal coupling and helps absorb demand spikes but requires explicit handling of delayed outcomes. | Return an order ID while fulfillment runs in the background. |
| Queue | Buffers messages for consumption by workers, usually distributing each message among competing consumers. It decouples production rate from processing capacity. | A queue of PDF generation tasks. |
| Publish/subscribe | A publisher sends one message to a topic; multiple subscribers receive their own copies according to subscription settings. Use it when several independent components need notification. | Notify billing and email services about an order. |
| Event bus | Accepts events and routes them to targets based on event properties and configured rules. Producers need not know particular consumers. | Route OrderPlaced events to fulfillment and audit targets. |
| Command vs event | A command requests an action; an event states that something has occurred. Commands often have a designated handler, while events may have multiple independent subscribers. | ShipOrder command versus OrderShipped event. |
| Idempotency | Repeating an operation with the same logical request does not create additional unintended effects. This is critical when delivery retries can duplicate messages. | Store a payment request ID so a retry does not charge twice. |
| Visibility timeout | A queue temporarily hides a received message from other consumers while it is processed. If it is not deleted before the timeout, it can become available again. | Allow a worker sufficient time to generate an invoice. |
| Dead-letter queue (DLQ) | Isolates repeatedly unprocessable messages or failed delivery attempts, depending on the service. Monitor, investigate and deliberately redrive messages rather than silently discarding them. | Inspect malformed order events after repeated failures. |
| Delivery guarantees | At-least-once delivery permits duplicates; ordering and deduplication depend on the service and configuration. Consumer-side idempotency is still required for exactly-once business effects. | After processing, a crash before acknowledgment can cause redelivery. |
| Backpressure | Limits or buffers incoming work when consumers cannot keep up. It protects downstream capacity and bounds overload. | Scale workers based on queue age while limiting database concurrency. |
| Orchestration vs choreography | Orchestration uses an explicit coordinator to govern a process; choreography has independent components react to events. Choose based on visibility, coupling and ownership of business decisions. | Checkout workflow coordinates payment and stock, while other services subscribe to OrderPlaced. |
| Saga | Coordinates multiple local transactions and uses compensating actions where needed instead of one distributed transaction. Compensation is a business action, not an automatic database rollback. | Release reserved inventory if payment fails. |

## AWS services

| Service | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) | Managed API entry point for supported HTTP, REST and WebSocket API types. Features differ by type; use authentication, routing, throttling and integrations as needed. | API Management (approximate) |
| [SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) | Durable managed message queue that consumers poll. Standard queues provide at-least-once delivery with best-effort ordering; FIFO queues offer ordering within message groups and deduplication features. Delete successfully processed messages. | Service Bus Queues |
| [SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) | Managed topic-based pub/sub that pushes messages to supported subscriptions, including SQS and Lambda. Fan-out to per-consumer queues when independent buffering and retry handling are required. | Service Bus Topics / Event Grid (approximate) |
| [EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) | Managed event bus with rules that match events and route to targets. Supports integration events and configurable delivery retry and DLQ options; event archives/replay are optional capabilities, not a work queue. | Event Grid (approximate) |
| [Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) | Executes state machines with tasks, branching, parallel execution, retries and failure handling. Useful for multi-step processes; compare Standard and Express workflow semantics, duration and pricing. | Durable Functions / Logic Apps |
| [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) | Invokes supported targets on one-time or recurring schedules. Useful for delayed work or periodic jobs without a permanently running scheduler process. | Logic Apps recurrence / Functions timer triggers |

## Comparisons

| Choice | Decision criteria |
| --- | --- |
| API Gateway vs ALB | API Gateway when API management and managed integrations matter; ALB for load balancing HTTP applications with host/path routing. |
| SQS vs SNS vs EventBridge | SQS buffers work for competing consumers; SNS fans out messages to subscriptions; EventBridge routes domain or integration events by rules. They may be combined. |
| Standard vs FIFO SQS | Standard for high-throughput parallel independent work; FIFO where order within a group or deduplication is important. Both still require safe handling of retries. |
| Step Functions vs event choreography | Step Functions when business progression, branching and observability need an explicit coordinator; choreography when independent reactions to domain events are sufficient. |
| Synchronous vs asynchronous processing | Synchronous when the caller requires an immediate result; asynchronous when background execution, buffering or delayed retries are acceptable. |

## Practical example — asynchronous order fulfillment

```mermaid
flowchart TD
    Client --> API[API Gateway / order service]
    API --> DB[(Order + outbox transaction)]
    DB --> PUB[Outbox publisher]
    PUB --> BUS[EventBridge]
    BUS --> Q[SQS fulfillment queue]
    BUS --> AQ[SQS audit queue]
    Q --> W[Idempotent fulfillment worker]
    W --> SF[Step Functions - payment and stock]
    Q -. repeated failures .-> DLQ[SQS DLQ]
```

An order is persisted along with an outbox event in one local transaction. A publisher delivers the event, potentially more than once. EventBridge routes it to independent queues. The fulfillment worker coordinates payment and stock reservation; the business process compensates or records failure if needed. Deduplicate using the order/event ID, monitor queue age and preserve failed messages for investigation.

**Exercise:** Model the case where payment succeeds but stock reservation fails. Simulate duplicate delivery and worker interruption. Design the status visible to the customer, the compensation and the recovery path.

For individual service diagrams and exam decision criteria, see [Amazon SQS vs SNS vs EventBridge](05-sqs-sns-eventbridge.md).

For transactional email and customer messaging, see [AWS email and customer notifications](05-email-notifications.md).

## Knowledge checklist

- [ ] Explain commands, events, queues, topics and event buses.
- [ ] Choose synchronous versus asynchronous processing.
- [ ] Design retries, DLQs and idempotent consumers.
- [ ] Explain orchestration, choreography and saga compensation.
- [ ] Distinguish SQS, SNS, EventBridge and Step Functions.

## References

- [AWS messaging decision guide](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/sns-or-sqs-or-eventbridge.html)
- [AWS application integration services](https://aws.amazon.com/products/application-integration/)
