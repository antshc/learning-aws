# AWS compute hosting — Solution Architect business cases

Realistic illustrative scenarios for choosing Elastic Beanstalk, ECS + Fargate, ECS + EC2 or Lambda. Companion to [Chapter 3 — Compute and hosting](03-compute-and-hosting.md) and [Compute services comparison](03-compute-services-comparison.md).

## 1. Elastic Beanstalk — online insurance portal

**Business requirements**

- Existing ASP.NET Core web application.
- Predictable customer traffic.
- Small development team without dedicated infrastructure specialists.

**Solution**

```mermaid
flowchart LR
    U[Customer] --> ALB
    subgraph EB[Elastic Beanstalk environment]
        ALB[Application Load Balancer] --> EC2[EC2 / ASP.NET Core]
    end
    EC2 --> DB[(RDS)]
```

**Rationale**

- Deploy the existing application without significant redesign.
- Automate provisioning, health monitoring, application deployment and scaling using the Beanstalk environment.
- Retain control over EC2 instance configuration.
- Reduce infrastructure administration compared with assembling these resources manually.

**Trade-off:** The team still configures and pays for the EC2-based environment, manages application security and chooses appropriate platform updates. Beanstalk manages instance lifecycle; keep production database resources independent of the application environment lifecycle.

## 2. ECS + Fargate — e-commerce microservices

**Business requirements**

- Independent order, payment and inventory services.
- Each service scales and deploys independently.
- No dedicated infrastructure management team.

**Solution**

```mermaid
flowchart TD
    U[Customer] --> ALB[Application Load Balancer]
    subgraph ECS[ECS services on Fargate]
        O[Order API]
        P[Payment API]
        I[Inventory worker]
    end
    ALB --> O
    ALB --> P
    O --> P
    O --> DB[(Order database)]
    O --> Q[SQS]
    Q --> I
```

The example shows one possible service arrangement. Keep the payment integration restricted and expose only routes intended for the respective clients.

**Rationale**

- Independent container deployments and scaling.
- No customer-managed EC2 worker instances.
- Supports continuously running APIs and background workers.
- Suitable for teams focusing on business functionality rather than host administration.

**Trade-off:** Fargate charges for allocated resources while tasks run. Configure task sizes, service scaling, network access and monitoring; evaluate ECS on EC2 if high sustained utilization or specialized host requirements change the economics.

## 3. ECS + EC2 — high-volume data processing

**Business requirements**

- Process millions of files daily.
- Predictable, continuously running workloads.
- Specialized compute and storage requirements.
- Optimize infrastructure costs.

**Solution**

```mermaid
flowchart LR
    S3[Input files in S3] --> Q[SQS]
    subgraph ECS[ECS cluster on EC2]
        E1[EC2 — Processing containers]
        E2[EC2 — Processing containers]
    end
    Q --> E1
    Q --> E2
    E1 --> DB[(DynamoDB)]
    E2 --> DB
```

S3 notifications enqueue file-processing jobs. Containers consume the jobs, retrieve the objects and persist processing status. Workers must safely handle retries and duplicate delivery.

**Rationale**

- Control instance types, storage and supported hardware.
- Consolidate multiple containers on shared instances.
- Potentially reduce costs for predictable, highly utilized capacity.
- Use Spot capacity for interruption-tolerant workers.

**Trade-off:** Greater responsibility for EC2 infrastructure, patching, cluster capacity and recovery. Benchmark actual workload utilization and pricing rather than assuming EC2 is always cheaper.

## 4. Lambda — document processing

**Business requirements**

- Customers upload invoices unpredictably.
- Extract and validate document metadata.
- Processing of each small document takes seconds.
- Avoid maintaining idle compute capacity.

**Solution**

```mermaid
flowchart LR
    U[Customer] --> S3[Uploaded invoices in S3]
    S3 --> L[Lambda]
    L <-->|Request and result| T[Amazon Textract]
    L --> DB[(DynamoDB)]
```

Lambda handles an S3 upload event, invokes a suitable Textract operation, validates the extracted information and saves the document status and metadata. Longer or multi-page document analysis may require asynchronous Textract processing with a separate completion handler rather than waiting inside one function invocation.

**Rationale**

- Event-driven execution upon file upload.
- Automatically scales with incoming events within configured and service limits.
- No persistent application servers.
- Usage-based pricing fits irregular short-lived workloads.

**Trade-off:** The standard invocation execution limit is 15 minutes. Handle retries, duplicates, concurrency limits and downstream service capacity. Textract and storage incur their own charges.

## Solution Architect decision guide

| Requirement | Preferred starting point |
| --- | --- |
| Traditional web application with simple deployment | Elastic Beanstalk |
| Containerized microservices with minimal host administration | ECS + Fargate |
| Containers, predictable high utilization and host control | ECS + EC2 |
| Short-lived, event-driven workload | Lambda |

These are scenario-specific decisions, not universal rules. Validate service constraints, availability requirements, workload behavior, team skills and actual costs before committing to a production architecture.

**ECS + EC2**, not Fargate + EC2, is the appropriate combination when the workload needs customer-managed EC2 capacity. Fargate and EC2 are alternative capacity types for ECS.

## References

- [Choosing an AWS compute service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-compute-service.html)
- [AWS Fargate or AWS Lambda?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/fargate-or-lambda.html)

[Back to Chapter 3 — Compute and hosting](03-compute-and-hosting.md)
