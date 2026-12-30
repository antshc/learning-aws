# Payment Idempotency

**Type:** Technical Approach

## Purpose

Prevent a customer from being charged twice when the outbox publisher republishes an event, SQS redelivers it, or the payment Lambda fails after the external provider has charged the customer.

## Concept

Use the [Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) and an idempotent consumer to achieve reliable event publication and a single business effect despite retries.

- **Store API:** Generates a stable `PaymentId` for one logical charge. Aurora commits the order, pending payment and `OrderCreated` outbox event in one transaction. The event carries the payment ID.
- **Outbox Publisher:** .NET Worker Service on ECS Fargate publishes committed events to SNS FIFO using a stable event ID. SNS/SQS routes OrderCreated to Inventory first; InventoryReserved activates the Payment Consumer Lambda.
- **Payment Consumer:** Uses `AWS.Lambda.Powertools.Idempotency` with DynamoDB persistence, keyed by the logical charge or refund ID per actionable SQS record. Powertools manages conditional writes, in-progress expiration and cached successful results.
- **Aurora PostgreSQL:** Authoritative payment record with a unique payment ID, a separate refund operation ID when compensation is required, immutable amount/currency for each operation, processing state and provider transaction ID. It survives the expiration of DynamoDB records.
- **Payment provider:** Receives the same application-generated payment ID as its idempotency key on each charge attempt, and a distinct RefundId persisted once against the original charge before attempting a full compensating refund after InventoryCommitRejected. Its deduplication contract prevents repeated operations within its supported window.

### DynamoDB record lifecycle

| Attribute (Powertools default) | Responsibility |
| --- | --- |
| `id` | Internal idempotency key derived from the logical charge or refund ID, scoped to the consumer. |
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
- MUST charge only after InventoryReserved and close the unattempted payment on InventoryRejected.
- MUST guard each individual SQS charge or refund operation with Powertools idempotency using its operation ID, not the SQS message ID or entire batch.
- MUST register the Lambda invocation context when guarding an individual payment operation so Powertools can calculate in-progress expiration.
- MUST consult the durable Aurora payment state whenever the guarded payment operation executes.
- MUST reuse the original payment ID as the external provider's idempotency key, with unchanged amount and currency.
- MUST use a separate stable RefundId for a compensating refund; do not reuse the charge key for a different operation.
- MUST reconcile an uncertain charge or refund against the provider before retrying outside its deduplication window.
- MUST stop automatic charging or refunding and flag the operation for reconciliation if the previous outcome cannot be established safely.
- MUST publish PaymentDeclined only after definitive confirmation that no charge occurred; a timeout is not a decline.
- MUST persist the authoritative provider result and corresponding outgoing saga event atomically in Aurora before acknowledging successful processing.
- MUST report an incomplete or concurrently processing SQS record as failed for retry rather than acknowledge it as successful; preserve FIFO ordering when reporting partial batch failures.
- MUST configure idempotency retention for the expected replay/recovery window.
- MUST NOT rely on DynamoDB TTL or SNS/SQS FIFO deduplication as the permanent protection against duplicate charges.
- MUST fence the former active region before activating payment consumers in the recovery region; regional locks alone do not ensure cross-region exclusivity.

## Example

Sketch — not the implementation. The Store API and inventory participant first commit OrderCreated and InventoryReserved respectively through the [Transactional Outbox](./01-e-commerce-platform-transactional-outbox.md). This swimlane starts at the payment queue and illustrates a successful charge followed by a Lambda timeout before the local result is saved:

```mermaid
%%{init: {'themeVariables': {'lineColor': '#8b949e'}}}%%
%% diagram-id: ecommerce-payment-idempotency-swimlane
swimlane-beta TB
  accTitle: Payment idempotency and recovery
  accDescr: Owners of lock acquisition, the external charge, timeout recovery and durable acknowledgment.

  subgraph queue [SQS FIFO - Payment queue]
    start([InventoryReserved available])
    deliver["1 - Deliver payment event"]
    redeliver["7a.1 - Redeliver unacknowledged event"]
    ack["10 - Delete message after successful Lambda response"]
    done([Payment complete])
  end
  subgraph lambda [Payment Lambda - Powertools]
    guard["2 - Start guarded processing"]
    request["5 - Charge using original PaymentId"]
    crash{"7 - Lambda times out before saving?"}
    resume["7a.2 - Retry guarded processing"]
    reconcile["7a.5a.1 - Reconcile or retry original key"]
    reuse["7a.5b.1 - Reuse durable successful result"]
  end
  subgraph dynamo [DynamoDB - Idempotency]
    lock["3 - Acquire in-progress record conditionally"]
    reclaim["7a.3 - Reclaim after in-progress expiration"]
    complete["9 - Mark record completed"]
  end
  subgraph db [Aurora PostgreSQL]
    read["4 - Read pending payment state"]
    reread["7a.4 - Read authoritative payment state"]
    paid{"7a.5 - Payment already completed?"}
    persist["8 - Save payment result and PaymentSucceeded outbox"]
  end
  subgraph provider [External payment provider]
    charge["6 - Charge once and return transaction ID"]
    existing["7a.5a.2 - Return existing charge if safe"]
  end
  start --> deliver --> guard --> lock --> read --> request --> charge --> crash
  crash -->|No| persist --> complete --> ack --> done
  crash -->|Yes| redeliver --> resume --> reclaim --> reread --> paid
  paid -->|Yes| reuse --> complete
  paid -->|No| reconcile --> existing --> persist
  classDef default fill:#242424,stroke:#8b949e,color:#c9d1d9,stroke-width:1px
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
- Terminate Lambda after the provider charge, before saving Aurora state; retry with the same payment ID and verify only one provider charge and one logical PaymentSucceeded event.
- Replay InventoryCommitRejected; verify only one full refund with the stable RefundId and one logical PaymentRefunded event.
- Replay after the DynamoDB record expires or is deleted; verify Aurora prevents another charge.
- Simulate an uncertain provider response beyond its idempotency window; verify no blind retry.
- Fail over regions and replay pending orders; verify the former region is fenced and the provider sees stable payment keys.

## References

- [AWS Lambda Powertools for .NET — Idempotency](https://docs.aws.amazon.com/powertools/dotnet/utilities/idempotency/)
- [DynamoDB — Time to Live](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
- [AWS Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

