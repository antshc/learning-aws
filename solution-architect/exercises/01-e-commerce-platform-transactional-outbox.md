# Transactional Outbox

**Type:** Architecture Pattern

## Purpose

Reliably publish order and saga events when the Store API or a saga participant commits business state in Aurora PostgreSQL, even if the API, worker, database connection or messaging service fails.

## Concept

The [Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) makes event creation part of the same local transaction as the business change.

- **Store API:** ASP.NET Core on ECS Fargate creates the order, pending payment and immutable `OrderCreated` event in one Aurora transaction. The API returns after commit without waiting for downstream processing.
- **Saga participants:** Inventory, Payment and Order State Lambda handlers commit their owned state change and outgoing business event in the same local Aurora transaction.
- **State store:** An outbox table in the same Aurora PostgreSQL database stores each event, its per-order sequence, publication state and retry information.
- **Outbox Publisher:** A dedicated .NET `BackgroundService` on ECS Fargate (two tasks across two AZs) polls committed records in bounded batches. PostgreSQL row-level locking coordinates claims; expiring leases allow recovery after a worker crash. No separate ALB is needed.
- **Message broker:** SNS FIFO routes accepted events by the EventType message attribute to independent SQS FIFO queues for inventory, payment, order state and notification, with separate delivery and processing DLQs. The publisher uses `EventId` as `MessageDeduplicationId` and `OrderId` as `MessageGroupId`.
- **Consumers:** Lambda functions process events independently and idempotently; payment uses the stable business `PaymentId`, not the publisher lease or SQS message identifier.

### Outbox record

| Field | Responsibility |
| --- | --- |
| `EventId` (primary key) | Stable, unique event identifier, reused on retries. |
| `OrderId` | Business correlation and FIFO message group. |
| `OrderSequence` | Monotonic per-order event sequence, allocated in the event creation transaction. |
| `EventType`, `Payload` | Immutable event contract, including PaymentId for OrderCreated. |
| `Status` | Pending, Publishing or Published. |
| `ClaimToken` | Unique per claim; protects updates from stale workers. |
| `LeaseExpiresAt` | Deadline after which another worker may reclaim the event. |
| `CreatedAt`, `PublishedAt` | Event age, audit and retention. |
| `AttemptCount`, `NextAttemptAt` | Retry tracking and backoff. |

The publisher claims an eligible batch containing only the earliest unpublished event per order using a short transaction with `SELECT ... FOR UPDATE SKIP LOCKED`, stores a claim token and lease, then commits. It sends events to SNS outside that transaction. After successful publication, it marks the record Published only if its claim token still matches. This prevents a stale worker from modifying a newer claim, although duplicate publication remains possible.

## Rules

- MUST commit the order, pending payment and outbox event in one Aurora transaction.
- MUST commit each participant's business-state transition and outgoing saga event atomically.
- MUST NOT publish events for rolled-back business transactions.
- MUST assign an immutable event ID and payload when creating the outbox record.
- MUST use a dedicated ECS Fargate worker service to continuously poll and publish committed events.
- MUST claim eligible records atomically using short PostgreSQL transactions and expiring leases.
- MUST NOT hold a database transaction or row lock open during the SNS network call.
- MUST bound publish duration and batch processing relative to the lease or renew the lease conditionally.
- MUST guard publication-state updates with the current claim token.
- MUST reuse the original event ID and order message group when retrying publication.
- MUST mark an event Published only after SNS acknowledges its acceptance; Published does not mean all consumers succeeded.
- MUST retry failed or uncertain publication with backoff; alert on persistent failure and preserve the event for recovery.
- MUST retain published events for the required replay, reconciliation and recovery window; clean up only eligible published records after that window.
- MUST use idempotent consumers because FIFO deduplication is time-limited and messages can be redelivered.
- MUST allocate a per-order sequence in the same transaction that creates the saga event.
- MUST publish only the earliest unpublished event per order; FIFO preserves broker acceptance order, not database creation order.
- MUST fence the former active region before starting the recovery publisher, then reconcile unfinished orders and replay required events with their original identities.

## Example

Sketch — not the implementation. A publisher crashes after SNS accepts the event, leaving its outbox record unpublished locally. For OrderCreated, only the inventory queue receives the event; later saga events are routed to their own subscribers:

```mermaid
%%{init: {'themeVariables': {'lineColor': '#8b949e'}}}%%
%% diagram-id: ecommerce-outbox-publication-swimlane
swimlane-beta TB
  accTitle: Transactional outbox publication and recovery
  accDescr: Owners of atomic event creation, publication, lease recovery and asynchronous consumption.

  subgraph api [Store API - ECS]
    start([Order received])
    prepare["1 - Create order, pending payment and event"]
  end
  subgraph db [Aurora PostgreSQL]
    commit["2 - Commit all three records atomically"]
    mark["6 - Mark Published if claim token matches"]
    published([Published; retain for replay])
  end
  subgraph workers [Outbox Publisher - ECS]
    claim["3 - Worker A claims event and stores lease"]
    decision{"5 - A records SNS acknowledgment?"}
    waitlease["5a.1 - Wait for expired lease"]
    reclaim["5a.2 - Worker B reclaims with new token"]
    republish["5a.3 - Retry with original event identity"]
  end
  subgraph broker [SNS FIFO and SQS FIFO]
    accepted["4 - Accept publish and route event"]
    repeated["5a.4 - Accept retry; suppress within dedup window"]
  end
  subgraph consumers [Subscribed saga consumers - Lambda]
    process["4a.1 - Process delivered events idempotently"]
    ack["4a.2 - Acknowledge successful processing"]
    finished([Order events processed])
  end
  start --> prepare --> commit --> claim
  claim -->|EventId and OrderId group| accepted
  accepted -->|Publish accepted| decision
  decision -->|Yes| mark
  mark --> published
  decision -->|No - A crashed| waitlease --> reclaim --> republish
  republish --> repeated -->|Acknowledged| mark
  accepted -->|Independent queue delivery| process --> ack --> finished
  repeated -.->|Possible duplicate| process
  classDef default fill:#242424,stroke:#8b949e,color:#c9d1d9,stroke-width:1px
```

## Benefits and Trade-offs

**Benefits**

- Committed orders retain their events during an API or broker failure.
- Rolling deployments and worker crashes do not permanently strand claimed events.
- Continuous ECS polling keeps publication latency low without coupling checkout to consumer availability.

**Trade-offs**

- The database and SNS do not share an atomic transaction; publication is at-least-once, not exactly-once.
- Polling creates database load and requires always-running worker capacity; bound batch size, polling interval and concurrency.
- Publisher acceptance and downstream completion are different states; consumer recovery and regional replay remain separate concerns.

## Validation

- Roll back order creation; verify no outbox event becomes eligible for publication.
- Crash the API after transaction commit; verify the publisher still delivers the event.
- Run multiple workers concurrently; verify a valid lease prevents another worker from claiming the same event and later events for the order cannot overtake the earliest unpublished event.
- Make SNS unavailable; verify the event remains recoverable and retries with backoff.
- Crash after SNS acknowledgment but before updating Aurora; verify the expired lease is reclaimed and the original event ID is reused.
- Replay after the FIFO deduplication window; verify consumers do not duplicate business effects.
- Fail over regions; verify unfinished orders can be reconciled and replayed from retained state.

## References

- [PostgreSQL — SELECT locking clause](https://www.postgresql.org/docs/current/sql-select.html)
- [Amazon SNS FIFO — Message deduplication](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-dedup.html)
- [Payment Idempotency](./01-e-commerce-platform-payment-idempotency.md)

