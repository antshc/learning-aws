# E-commerce Platform Architecture Review

## Review basis and time-box

Reviewed:

- [Exercise requirements](./01-e-commerce-platform.md)
- [Submitted Draw.io solution](./01-e-commerce-platform-solution.drawio), including its embedded notes

The exercise is estimated at **20–30 minutes**. This review therefore evaluates the presence and correctness of the required architecture decisions, not detailed implementation plans, quotas, runbooks, schemas, or production evidence. Items below are treated as gaps only when they affect a stated requirement or one of the assignment deliverables.

The target design is documented in [the alternative solution](./01-e-commerce-platform-alternative.md).

## Verdict

**Not ready for a full score**

The submission selects several suitable AWS services and addresses most requirement groups at a high level. However, the diagram does not connect those services into a complete and internally consistent architecture.

The highest-impact gaps are:

- The multi-AZ and regional disaster-recovery topology is not shown.
- The messaging path is missing durable per-consumer queues and DLQs.
- Payment deduplication is described too vaguely.
- HTTPS, authentication, secret rotation, and private networking are represented as disconnected components.
- The stated RPO/RTO cannot be achieved or evaluated from the current proposal.

### Indicative score

| Scoring area | Available | Credit | Time-box assessment |
| --- | ---: | ---: | --- |
| Compute and scalability | 15 | 8 | ECS Fargate, ALB, and autoscaling are identified; capacity and scaling trigger are not specified |
| Networking | 15 | 6 | VPC/subnets and VPN are named, but multi-AZ placement and private routes/rules are incomplete |
| Data and storage | 15 | 8 | PostgreSQL, S3, caching, and ElastiCache are appropriate; cart durability and data recovery need correction |
| Messaging | 15 | 6 | SNS and a saga concept are present, but durable queues, DLQs, and the deduplication contract are incomplete |
| Security | 15 | 6 | Cognito, ACM, Secrets Manager, and rotation appear, but are not wired into a complete security flow |
| High availability and recovery | 15 | 3 | AZ failure and snapshot-based recovery are discussed, but neither regional replication nor 30-minute recovery is demonstrated |
| Monitoring and cost optimization | 10 | 4 | CloudWatch, X-Ray, and cost alerts are mentioned, but backlog/change-tracking and cost choices need one more level |
| **Total** | **100** | **41** | Good service awareness, but significant architecture and flow gaps |

This is an indicative review score, not an official assessment.

## Strengths

Within the exercise time limit, the following choices are strong:

- ECS Fargate with an ALB is a reasonable low-management API platform.
- S3 and CloudFront fit the React frontend and international product images.
- Aurora/RDS PostgreSQL fits orders and payments requiring relational transactions.
- ElastiCache is reasonable for frequently accessed product information.
- SNS is a suitable starting point for independently delivered order events.
- Cognito, ACM, and Secrets Manager are appropriate AWS-managed controls.
- S3 versioning recognizes the accidental file-deletion requirement.
- CloudWatch and X-Ray recognize the need for operational observability.

## Findings

| ID | Priority | Evidence in submission | Gap and impact | Minimal 30-minute fix |
| --- | --- | --- | --- | --- |
| F1 | **Blocker** | The DR note proposes five-minute snapshots and backups in a recovery region. | A snapshot schedule is not a complete regional RPO/RTO design and may not restore the application within 30 minutes. | Show Aurora Global Database, or another continuously replicated PostgreSQL secondary, plus warm DR compute and Route 53 failover. State that the strategy is tested against RPO < 5 and RTO < 30. |
| F2 | **High** | SNS delivers directly to email, payment, and inventory. No consumer SQS queues or DLQs are shown. | A consumer failure has no visible independent backlog or recoverable queue boundary. | Use `SNS -> one SQS queue per consumer -> consumer Lambda`; attach a DLQ to each queue. |
| F3 | **High** | The note says to store idempotency state before sending and change it after success. | The unique key, transaction boundary, crash behavior, and external payment contract are undefined. Duplicate payment remains possible. | State `order + outbox event` in one DB transaction, then use `event/payment ID` and the payment provider's idempotency key. |
| F4 | **High** | Backend, database, and cache subnets are shown without two-AZ placement or distinct public/private/data tiers. | The claim that an AZ failure is survived automatically is not demonstrated. | Add two AZs, public ALB subnets, private app subnets, isolated data subnets, and security-group direction. |
| F5 | **High** | Route 53, ACM, Cognito, WAF, Secrets Manager, and VPC integration are isolated or mentioned only in notes. | HTTPS, authentication, secret retrieval, and private integration are not end-to-end flows. | Add one labeled request path: `Route 53 -> CloudFront/ALB -> API`, with `Cognito JWT`, `ACM/WAF`, `task role`, and `Secrets Manager` annotations. |
| F6 | **Medium** | Shopping carts are stored directly in ElastiCache. | Carts may disappear during eviction, failover, or restart; the cache is shown as the source of truth. | Use DynamoDB for durable carts with TTL; retain ElastiCache only for product caching. |
| F7 | **Medium** | CloudFront is described as routing `/api/*`, and no public/private cache behavior is shown. | Transactional or authenticated responses could be cached incorrectly. | State that CloudFront caches only public SPA, image, and catalog paths. ALB receives private API traffic without caching. |
| F8 | **Medium** | The write database and read replica are not connected to a clear endpoint or consistency rule. | Read-after-write behavior and failover are ambiguous. | Use Aurora Multi-AZ and note that writes and transaction-sensitive reads use the writer endpoint. |
| F9 | **Medium** | Monitoring lists CloudWatch/X-Ray, but no key alert condition is provided. | The backlog, application-error, and infrastructure-change requirements are only partial. | Name alarms for 5xx/latency, `ApproximateAgeOfOldestMessage`, DLQ depth, plus CloudTrail and AWS Config. |
| F10 | **Medium** | The diagram contains both SNS fan-out and an unconnected Step Functions saga. | The component that owns the order lifecycle and compensation is unclear. | Pick one primary model: SNS/SQS choreography is sufficient for this 30-minute exercise. |
| F11 | **Low** | Some elements and arrows use placeholder descriptions or no endpoint labels. | Reviewers cannot reliably infer flow direction, protocols, or ownership. | Replace placeholders and label the main synchronous, asynchronous, and replication relationships. |

## Requirement coverage

| Requirement | Status | Reviewer note |
| --- | --- | --- |
| Automatic scaling for 200–2,000 RPS | Partial | Correct compute choice, but no target-tracking trigger or capacity check |
| HTTPS frontend and API | Partial | ACM is present, but attachments and redirects are not shown |
| Private database and backend | Partial | Subnets exist, but placement, routes, and security groups are incomplete |
| Encrypted ERP connection | Partial | Site-to-Site VPN is labeled but not connected to a VPN/Transit Gateway topology |
| Secure, rotated DB credentials | Covered conceptually | Secrets Manager and rotation Lambda are shown; connect them to the API/task role |
| Relational orders/payments | Covered | PostgreSQL is appropriate |
| Fast carts | Gap | ElastiCache should not be the durable source of truth |
| Global images | Covered | S3 + CloudFront is appropriate |
| Cached product information | Covered conceptually | ElastiCache is selected; briefly state cache-aside and TTL |
| Asynchronous order processing | Partial | Event flow exists but lacks the durable consumer queue boundary |
| Independent event consumers | Partial | Consumer services exist, but there are no separate SQS queues |
| Recoverable failures | Gap | DLQs/redrive are not represented |
| No duplicate payments | Gap | Idempotency concept lacks a key and atomic boundary |
| Automatic AZ survival | Gap | No visible two-AZ deployment |
| Region recovery with RPO 5 / RTO 30 | Gap | Five-minute snapshots do not prove the required recovery |
| Recover deleted DB records/files | Partial | Backups/versioning are mentioned; deletion recovery flow is missing |
| Monitor errors and performance | Partial | Services are named without key alarms |
| Alert on growing backlog | Gap | No queue age/backlog alarm |
| Track AWS changes | Gap | CloudTrail and Config are missing |
| Budget alert | Partial | Cost alert is mentioned but not tied to AWS Budgets |

## Assignment-deliverable check

| Required deliverable | Status | Reason |
| --- | --- | --- |
| Architecture diagram | Partial | Main components exist, but several relationships and deployment boundaries are incomplete |
| Service selection and rationale | Partial | Services are visible; some choices have rationale only in notes |
| VPC, subnet, and AZ configuration | Gap | AZs and tiered subnet topology are not explicit |
| Communication flow | Gap | Main request, event, secret, and failover flows need clearer connections |
| Scaling strategy | Partial | Autoscaling is stated but not tied to a metric |
| Authentication and security | Partial | Services are selected but not connected end-to-end |
| Backup and DR strategy | Gap | Regional replication and RTO validation are absent |
| Cost optimization | Partial | Managed services reduce operations, but cost drivers/trade-offs need a short rationale |

## Minimum changes for a 100% target

Within 30 minutes, prioritize only these changes:

1. Draw **two AZs** with public ALB, private ECS/Lambda, and isolated data subnets.
2. Replace the generic order flow with **SNS FIFO → one SQS FIFO per consumer → DLQ**.
3. Add a short annotation: **Aurora transaction stores Order + Outbox Event; payment uses an idempotency key**.
4. Use **DynamoDB for carts** and ElastiCache only for product cache.
5. Add **Aurora Global Database + warm recovery stack + Route 53 failover**.
6. Connect **CloudFront/ALB ↔ ACM/WAF**, **API ↔ Cognito/Secrets Manager**, and **ERP ↔ Site-to-Site VPN**.
7. Add the four monitoring items that directly match the brief:
   - Application 5xx/latency.
   - Queue age/backlog and DLQ.
   - CloudTrail/Config.
   - AWS Budgets.

Items such as detailed runbooks, event schemas, capacity models, migration plans, and retention matrices are useful in a production review but are not necessary to earn full credit for this 20–30 minute exercise.

## Reviewer disposition

**Request a focused revision, then re-score.** The service choices indicate the right direction; the revision mainly needs to make the topology and critical flows unambiguous.
