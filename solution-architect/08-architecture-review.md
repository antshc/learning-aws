# 8. Architecture review

**Goal:** Translate business requirements into a defensible AWS architecture and evaluate its trade-offs using measurable criteria.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| Functional requirement | Describes behavior the system must provide. Establish business flows before selecting cloud services. | A customer can place and track orders. |
| Quality attribute / non-functional requirement | Describes how well the solution must operate under specified conditions. Make reliability, security, latency and cost expectations measurable where possible. | 95% of valid order reads respond within 250 ms below a specified load. |
| Availability | Proportion of defined time or requests that the service is usable under its measurement definition. Measure from the user's perspective rather than from instance health alone. | Successful valid requests / all valid requests across 30 days. |
| Reliability and resilience | Reliability concerns consistent correct operation; resilience is the ability to withstand and recover from disruptions. Redundancy, isolation and tested recovery support these qualities. | A failed AZ does not stop order reads; interrupted worker jobs resume safely. |
| Scalability and performance | Scalability describes the ability to handle growing workload; performance concerns behavior such as latency and throughput at a specified load. Measure both under realistic demand. | Compare p95 and throughput for 100 and 1,000 requests/s. |
| Bottleneck | Resource or dependency that limits throughput or latency. Adding capacity elsewhere may not help until the actual constraint is addressed. | A database connection limit prevents additional API replicas improving throughput. |
| Failure domain and blast radius | Failure domains define components vulnerable to common failures; blast radius describes the scope of impact. Separate accounts, AZs and workload boundaries where justified. | Production isolation prevents a development mistake affecting live resources. |
| Trade-off | Improving one quality can increase cost, complexity or reduce another quality. Document why the chosen balance fits the business rather than maximizing every dimension. | Multi-region replication improves some recovery options but adds consistency and operational complexity. |
| Cost drivers and unit economics | Identify expenses by storage, compute, requests, network transfer and other service-specific dimensions. Relate cost to business activity instead of tracking only the aggregate bill. | Infrastructure cost per completed order. |
| Sustainability | Reduce unnecessary resource usage while meeting actual workload requirements. Measure utilization, data lifecycle and efficiency improvements rather than assuming a service label proves sustainability. | Right-size compute and archive infrequently used data. |
| Architecture decision record (ADR) | Captures significant design decisions, their context and rationale. Keep it focused on why; link to separate technical design details where useful. | Choose ECS over EKS because the team needs no Kubernetes-specific capabilities. |

## AWS services and tools

| Service / tool | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html) | Provides a structured workload review using framework questions, risk identification and improvement tracking. It is an assessment process, not proof that the architecture is correct. | Azure Well-Architected Review |
| [AWS Pricing Calculator](https://calculator.aws/) | Builds estimates from chosen services, regions and assumed usage. Use multiple scenarios and compare monthly estimates against observed workloads; assumptions and pricing can change. | Azure Pricing Calculator |
| [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) | Analyzes actual and estimated cost trends by relevant dimensions. Compare forecasts and real bills to find cost-estimation errors. | Azure Cost Management |
| [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html) | Offers optimization recommendations from supported resource configuration and utilization data. Treat recommendations as inputs and validate workload performance before applying changes. | Azure Advisor (approximate) |

## The six Well-Architected pillars

| Pillar | What to review | Example evidence |
| --- | --- | --- |
| Operational excellence | Delivery automation, observability, incident response and ongoing improvement. | Tested rollback procedure and actionable alarms. |
| Security | Identity, data protection, network exposure, vulnerability handling and security response. | IAM access review, encryption configuration and authorization tests. |
| Reliability | Failure isolation, dependencies, fault handling, backup and recovery. | Multi-AZ failover test and measured RTO/RPO. |
| Performance efficiency | Resource selection, scaling, workload bottlenecks and performance testing. | Load test with p95 latency and throughput. |
| Cost optimization | Cost attribution, utilization, pricing model and resource lifecycle. | Estimate vs actual cost and cost per transaction. |
| Sustainability | Efficient resource utilization and elimination of unnecessary storage or processing. | Idle resource removal and data lifecycle policies. |

## Architecture decision examples

| Requirement | Options | Decision and rationale |
| --- | --- | --- |
| Highly variable demand, short API invocations | Lambda, ECS | Start with Lambda if the runtime and integration constraints are met; validate concurrency, cost and latency at peak. |
| Long-running containerized backend | ECS/Fargate, ECS on EC2, EKS | Choose ECS/Fargate for manageable packaged workloads without Kubernetes dependency; consider alternative capacity models for workload economics or host requirements. |
| Orders require related data and transactional updates | RDS/Aurora, DynamoDB | Prefer a relational model when SQL, constraints and complex transactional queries dominate. Evaluate engine fit and recovery. |
| Independent consumers need order notifications | SQS, SNS, EventBridge | Route domain events with EventBridge or publish through SNS; subscribe per-consumer queues for independent buffering and retries. |
| Recovery from an AZ-level failure | Multi-AZ vs multi-region | Use a tested multi-AZ design if it meets business objectives; choose multi-region only when regional risk or other requirements justify added complexity. |
| Predictable production baseline and interruptible batch jobs | On-demand, commitments, Spot | Evaluate commitments for the stable eligible baseline and Spot for restartable workers after measuring demand; retain on-demand flexibility where uncertainty is high. |

## Practical example — review an e-commerce platform

Illustrative requirements: a React UI, transactional order writes, asynchronous fulfillment and private database. Set sample targets of p95 API latency below 250 ms at 200 requests/s, RTO of 30 minutes and RPO of 5 minutes. These are goals to validate, not guaranteed service outcomes.

```mermaid
flowchart TD
    U[Customer] --> CDN[CloudFront / S3 frontend]
    U --> ALB[ALB + WAF]
    U --> COG[Cognito]
    COG -. identity token .-> U
    ALB --> ECS[ECS service across AZs]
    ECS --> DB[(RDS / Aurora)]
    DB --> PUB[Outbox publisher]
    PUB --> BUS[EventBridge]
    BUS --> Q[SQS]
    Q --> W[ECS / Lambda fulfillment worker]
    W --> DB
    DB --> BACK[Backups]
    ECS --> MON[CloudWatch]
    W --> MON
```

| Review question | Verification exercise |
| --- | --- |
| Can users authenticate and access only their own orders? | Test invalid/expired tokens, ownership checks and direct access denial. |
| Does automatic scaling meet peak demand? | Load-test at 200 requests/s with realistic reads and writes; examine p95, queue age and database capacity. |
| Can the service tolerate an AZ outage? | Check dependency placement and exercise failover in a safe environment. |
| Can interrupted fulfillment recover? | Replay duplicate events and kill a worker during processing; validate idempotency and compensation. |
| Are the recovery targets realistic? | Restore and cut over in a controlled recovery test; measure RTO/RPO end to end. |
| What does the architecture cost? | Estimate baseline, peak and failure/recovery scenarios; compare actual tagged costs and per-order unit cost. |

**Exercise:** Write a short ADR for compute, data storage and messaging. List assumptions and non-obvious consequences. Compare estimates, test bottlenecks and record any unmet targets before declaring the architecture ready.

## Knowledge checklist

- [ ] Convert business needs into measurable quality attributes.
- [ ] Explain all six Well-Architected pillars and how they interact.
- [ ] Defend compute, networking, data and integration decisions.
- [ ] Explain multi-AZ/multi-region trade-offs and tested recovery.
- [ ] Identify actual cost drivers, bottlenecks and failure boundaries.
- [ ] Record significant architecture decisions and their rationale.

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Solutions Architect Associate exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)
