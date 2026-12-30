# Payment Idempotency

**Type:** Technical Approach

## Purpose

Prevent a customer from being charged twice when the outbox publisher republishes an event, SQS redelivers it, or the payment Lambda fails after the external provider has charged the customer.

## Concept

Use the [Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) and an idempotent consumer to achieve reliable event publication and a single business effect despite retries.

- **Store API:** Generates a stable `PaymentId` for one logical charge. Aurora commits the order, pending payment and `OrderCreated` outbox event in one transaction. The event carries the payment ID.
- **Outbox Publisher:** .NET Worker Service on ECS Fargate publishes committed events to SNS FIFO using a stable event ID. SQS FIFO delivers them to the Payment Consumer Lambda.
- **Payment Consumer:** Uses `AWS.Lambda.Powertools.Idempotency` with DynamoDB persistence, keyed by the logical payment ID per SQS record. Powertools manages conditional writes, in-progress expiration and cached successful results.
- **Aurora PostgreSQL:** Authoritative payment record with a unique payment ID, immutable amount/currency for that operation, processing state and provider transaction ID. It survives the expiration of DynamoDB records.
- **Payment provider:** Receives the same application-generated payment ID as its idempotency key on every attempt for that charge. Its own deduplication contract prevents a repeated external charge within its supported window.

### DynamoDB record lifecycle

| Attribute (Powertools default) | Responsibility |
| --- | --- |
| `id` | Internal idempotency key derived from the logical payment ID, scoped to the consumer. |
| `status` | In-progress or completed execution. |
| `in_progress_expiration` | Processing lock deadline, derived from the Lambda invocation's remaining execution time. |
| `expiration` | Logical idempotency retention deadline and DynamoDB TTL attribute. |
| `data` | Cached successful result; not the authoritative payment record. |

Powertools creates the in-progress record before executing payment logic and completes it after successful processing. A concurrent duplicate cannot acquire the unexpired lock. After a hard timeout, the next invocation can reclaim expired processing even if the record still exists. Unhandled exceptions inside the guarded operation can cause Powertools to delete the record, allowing an earlier retry.

TTL is separate from lock expiration: DynamoDB eventually deletes expired items, but Powertools can regard a record as expired before physical deletion. The application does not implement its own distributed lock.

## Rules

- MUST create one stable payment ID per logical charge before publishing its event.
- MUST commit the order, pending payment and outbox event atomically in Aurora.
- MUST reuse the original event ID when republishing an outbox event.
- MUST guard each individual SQS payment record with Powertools idempotency using its payment ID, not the SQS message ID or the entire batch.
- MUST register the Lambda invocation context when guarding an individual payment operation so Powertools can calculate in-progress expiration.
- MUST consult the durable Aurora payment state whenever the guarded payment operation executes.
- MUST reuse the original payment ID as the external provider's idempotency key, with unchanged amount and currency.
- MUST reconcile an uncertain charge against the provider before retrying outside its deduplication window.
- MUST stop automatic charging and flag the payment for reconciliation if the previous outcome cannot be established safely.
- MUST persist the authoritative provider result in Aurora before returning a successful payment-processing result.
- MUST report an incomplete or concurrently processing SQS record as failed for retry rather than acknowledge it as successful; preserve FIFO ordering when reporting partial batch failures.
- MUST configure idempotency retention for the expected replay/recovery window.
- MUST NOT rely on DynamoDB TTL or SNS/SQS FIFO deduplication as the permanent protection against duplicate charges.
- MUST fence the former active region before activating payment consumers in the recovery region; regional locks alone do not ensure cross-region exclusivity.

## Example

Sketch — not the implementation. Successful charge followed by a Lambda timeout before the local result is saved:

```mermaid
sequenceDiagram
    participant API as Store API (ECS)
    participant DB as Aurora PostgreSQL
    participant Outbox as Outbox Publisher (ECS)
    participant SNS as SNS FIFO
    participant Q as SQS FIFO
    participant L as Payment Lambda + Powertools
    participant D as DynamoDB
    participant P as Payment Provider

    API->>DB: Commit Order + Pending Payment + Outbox
    Outbox->>DB: Read committed events
    Outbox->>SNS: Publish OrderCreated with PaymentId
    SNS->>Q: Fan out payment event
    SNS-->>Outbox: Acknowledge publication
    Outbox->>DB: Mark event published
    Q->>L: Deliver event (via event source mapping)
    L->>D: Acquire idempotency record conditionally
    D-->>L: Acquired, in progress
    L->>DB: Read payment state
    L->>P: Charge using stable PaymentId key
    P-->>L: Charge successful, ProviderTransactionId
    Note over L,DB: Lambda times out before saving result
    Note over D: In-progress deadline expires; record may remain
    Note over Q: Message is not acknowledged

    Q->>L: Redeliver event
    L->>D: Reclaim expired in-progress record
    D-->>L: Acquired
    L->>DB: Read authoritative payment state
    alt Already completed in Aurora
        DB-->>L: Existing successful result
    else Payment still pending or uncertain
        L->>P: Reconcile or retry with original key within safe window
        P-->>L: Existing successful charge (same transaction)
        L->>DB: Persist successful payment and provider ID
    end
    L->>D: Mark idempotency record completed
    L-->>Q: Successful processing (event source deletes message)
    Note over D,DB: TTL eventually removes cached record; Aurora retains outcome
```

## Benefits and Trade-offs

**Benefits**

- Powertools handles concurrent invocation protection without custom lock code.
- Retries and outbox replays do not create an additional charge when the provider honors the idempotency contract.
- Historical replays remain safe after DynamoDB expiration because Aurora owns the durable payment result.

**Trade-offs**

- DynamoDB is an additional state store; the external payment and Aurora update are not one atomic transaction.
- Provider idempotency retention is finite; uncertain outcomes require reconciliation and may require operator intervention.
- DR failover must prevent simultaneous processing in both regions.

## Validation

- Deliver duplicate events concurrently; only one logical charge succeeds.
- Terminate Lambda after the provider charge, before saving Aurora state; retry with the same payment ID and verify only one provider transaction.
- Replay after the DynamoDB record expires or is deleted; verify Aurora prevents another charge.
- Simulate an uncertain provider response beyond its idempotency window; verify no blind retry.
- Fail over regions and replay pending orders; verify the former region is fenced and the provider sees stable payment keys.

## References

- [AWS Lambda Powertools for .NET — Idempotency](https://docs.aws.amazon.com/powertools/dotnet/utilities/idempotency/)
- [DynamoDB — Time to Live](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
- [AWS Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

