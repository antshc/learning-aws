# Transactional Outbox

**Type:** Architecture Pattern

## Purpose

Reliably publish order events when the Store API commits an order in Aurora PostgreSQL, even if the API, publisher, database connection or messaging service fails. Keep payment, inventory and notification processing asynchronous and independent.

## Concept

The [Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) makes event creation part of the same local transaction as the business change.

- **Store API:** ASP.NET Core on ECS Fargate creates the order, pending payment and immutable `OrderCreated` event in one Aurora transaction. The API returns after commit without waiting for downstream processing.
- **State store:** An outbox table in the same Aurora PostgreSQL database stores each event, its publication state and retry information.
- **Outbox Publisher:** A dedicated .NET `BackgroundService` on ECS Fargate (two tasks across two AZs) polls committed records in bounded batches. PostgreSQL row-level locking coordinates claims; expiring leases allow recovery after a worker crash. No separate ALB is needed.
- **Message broker:** SNS FIFO fans out each accepted event to independent SQS FIFO queues for payment, inventory and notification. The publisher uses `EventId` as `MessageDeduplicationId` and `OrderId` as `MessageGroupId`.
- **Consumers:** Lambda functions process events independently and idempotently; payment uses the stable business `PaymentId`, not the publisher lease or SQS message identifier.

### Outbox record

| Field | Responsibility |
| --- | --- |
| `EventId` (primary key) | Stable, unique event identifier, reused on retries. |
| `OrderId` | Business correlation and FIFO message group. |
| `EventType`, `Payload` | Immutable event contract, including PaymentId for OrderCreated. |
| `Status` | Pending, Publishing or Published. |
| `ClaimToken` | Unique per claim; protects updates from stale workers. |
| `LeaseExpiresAt` | Deadline after which another worker may reclaim the event. |
| `CreatedAt`, `PublishedAt` | Event age, audit and retention. |
| `AttemptCount`, `NextAttemptAt` | Retry tracking and backoff. |

The publisher claims an eligible batch using a short transaction with `SELECT ... FOR UPDATE SKIP LOCKED`, stores a claim token and lease, then commits. It sends events to SNS outside that transaction. After successful publication, it marks the record Published only if its claim token still matches. This prevents a stale worker from modifying a newer claim, although duplicate publication remains possible.

## Rules

- MUST commit the order, pending payment and outbox event in one Aurora transaction.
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
- MUST preserve per-order publication order if dependent events for the same order are introduced; FIFO preserves broker acceptance order, not database creation order.
- MUST fence the former active region before starting the recovery publisher, then reconcile unfinished orders and replay required events with their original identities.

## Example

Sketch — not the implementation. A publisher crashes after SNS accepts the event, leaving its outbox record unpublished locally:

```mermaid
sequenceDiagram
    participant API as Store API (ECS)
    participant DB as Aurora PostgreSQL
    participant A as Publisher A (ECS)
    participant B as Publisher B (ECS)
    participant SNS as SNS FIFO
    participant Q as SQS FIFO queues
    participant C as Lambda consumers

    API->>DB: BEGIN
    API->>DB: Insert Order + Pending Payment + Pending Outbox
    API->>DB: COMMIT
    DB-->>API: Committed

    A->>DB: Claim pending event (short transaction)
    DB-->>A: Publishing, claim token A, lease deadline
    A->>SNS: Publish stable EventId and OrderId group
    SNS->>Q: Fan out to payment, inventory, notification
    SNS-->>A: Accepted

    alt Publisher records acknowledgment
        A->>DB: Mark Published if claim token A matches
    else Publisher crashes before marking Published
        Note over A,DB: Record remains Publishing
        B->>DB: Poll while lease is valid
        DB-->>B: Event not claimable
        Note over DB: Lease expires
        B->>DB: Reclaim using new claim token B
        DB-->>B: Same event and payload
        B->>SNS: Retry with original EventId and OrderId
        Note over SNS,Q: Suppressed within dedup window; duplicate possible later
        SNS-->>B: Accepted
        B->>DB: Mark Published if claim token B matches
    end

    Q->>C: Deliver or redeliver event
    C-->>Q: Acknowledge after idempotent processing
    Note over DB: Retain Published event until recovery window expires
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
- Run multiple workers concurrently; verify a valid lease prevents another worker from claiming the same event.
- Make SNS unavailable; verify the event remains recoverable and retries with backoff.
- Crash after SNS acknowledgment but before updating Aurora; verify the expired lease is reclaimed and the original event ID is reused.
- Replay after the FIFO deduplication window; verify consumers do not duplicate business effects.
- Fail over regions; verify unfinished orders can be reconciled and replayed from retained state.

## References

- [PostgreSQL — SELECT locking clause](https://www.postgresql.org/docs/current/sql-select.html)
- [Amazon SNS FIFO — Message deduplication](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-dedup.html)
- [Payment Idempotency](./01-e-commerce-platform-payment-idempotency.md)

