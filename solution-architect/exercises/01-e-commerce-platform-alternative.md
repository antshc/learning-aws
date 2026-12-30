# E-commerce Platform Alternative Solution

## Purpose

This is a 20–30 minute, reviewer-oriented target design for the [e-commerce platform exercise](./01-e-commerce-platform.md). It addresses the gaps in [the architecture review](./01-e-commerce-platform-review.md) without expanding into implementation detail.

## Executive decision

Use a low-management, Multi-AZ AWS architecture with:

- ECS Fargate for the ASP.NET Core API.
- Aurora PostgreSQL for transactional orders and payments.
- DynamoDB for carts and idempotency records.
- S3 and CloudFront for frontend assets and images.
- SNS FIFO plus one SQS FIFO queue per consumer for asynchronous orders.
- A warm-standby recovery region to meet the 5-minute RPO and 30-minute RTO.

## C4 deployment diagram

```mermaid
---
config:
  c4:
    c4ShapePadding: 16
---
%% diagram-id: ecommerce-multi-region-deployment
C4Deployment
    title Deployment diagram for the E-commerce Platform

    Person(customer, "Customer", "Browses products and places orders")
    System_Ext(identity, "Cognito", "Authenticates customers and issues JWT tokens")
    System_Ext(payment_provider, "Payment Provider", "Processes tokenized payments")
    System_Ext(erp, "On-premises ERP", "Exchanges approved business data")

    Deployment_Node(global_edge, "AWS Global Edge", "Managed services", "DNS, TLS, content delivery, and web protection") {
        Container(route53, "Route 53", "AWS DNS", "Resolves storefront/API names and performs regional failover")
        Container(cloudfront, "CloudFront + WAF", "AWS edge", "Caches public assets and protects internet requests")
        Container(static_assets, "Frontend and Images", "Amazon S3", "React SPA and public product images")
    }

    Deployment_Node(primary, "Primary Region", "AWS Region", "Active production region") {
        Deployment_Node(vpc, "Production VPC", "Amazon VPC", "Public, private application, and isolated data subnets across two AZs") {
            Deployment_Node(public_tier, "Public Subnets - 2 AZs", "Public subnets", "Internet-facing entry tier") {
                Container(alb, "Application Load Balancer", "AWS ALB + ACM + WAF", "Terminates HTTPS and distributes API traffic")
            }
            Deployment_Node(app_tier, "Private App Subnets - 2 AZs", "Private subnets", "No public IPs") {
                Container(api, "Store API", "ASP.NET Core on ECS Fargate", "Handles catalog, cart, order, and invoice requests")
                Container(publisher, "Outbox Publisher", "Lambda or ECS worker", "Publishes committed order events")
                Container(consumers, "Order Consumers", "AWS Lambda", "Independent payment, inventory, and notification handlers")
            }
            Deployment_Node(data_tier, "Isolated Data Subnets - 2 AZs", "Private subnets", "Accessible only through service security groups") {
                ContainerDb(aurora, "Transactional Database", "Aurora PostgreSQL Multi-AZ", "Orders, payments, inventory, products, and transactional outbox")
                ContainerDb(carts, "Carts and Idempotency", "DynamoDB", "Durable cart and duplicate-payment protection records")
                ContainerDb(cache, "Product Cache", "ElastiCache Multi-AZ", "Frequently accessed product information")
            }
            Deployment_Node(integration_tier, "Managed Integration Tier", "Regional AWS services", "Durable events, files, secrets, and operations") {
                ContainerQueue(events, "Order Fan-out", "SNS FIFO + 3 SQS FIFO queues", "Separate payment, inventory, and notification backlogs")
                ContainerQueue(dlqs, "Consumer DLQs", "SQS DLQs", "Recoverable poison messages with redrive")
                Container(invoices, "Private Invoices", "S3 + KMS", "Encrypted, versioned invoice PDFs")
                Container(secrets, "Database Secrets", "Secrets Manager", "Encrypted secrets with managed rotation")
                Container(observability, "Operations", "CloudWatch, X-Ray, CloudTrail, Config", "Metrics, traces, audit, alerts, and dashboards")
                Container(budgets, "Cost Controls", "Budgets + Cost Anomaly Detection", "Budget and anomaly notifications")
            }
        }
    }

    Deployment_Node(dr, "Disaster Recovery Region", "AWS Region", "Warm standby for regional failure") {
        Deployment_Node(dr_vpc, "Recovery VPC", "Amazon VPC", "Pre-deployed minimum two-AZ application capacity") {
            Container(dr_alb, "Recovery ALB", "AWS ALB + ACM", "Accepts traffic after DNS failover")
            Container(dr_api, "Recovery API", "ASP.NET Core on ECS Fargate", "Warm application capacity")
            ContainerDb(dr_aurora, "Aurora Global Secondary", "Aurora PostgreSQL", "Promoted after regional failure")
            ContainerDb(dr_carts, "Global Cart Replica", "DynamoDB Global Tables", "Regional cart and idempotency replica")
            Container(dr_files, "Replicated Files", "S3 CRR + versioning", "Frontend, image, and invoice recovery copies")
        }
    }

    Rel(customer, route53, "Resolves", "DNS and HTTPS")
    Rel(route53, cloudfront, "Routes storefront traffic to", "DNS")
    Rel(route53, alb, "Routes API traffic to", "DNS")
    Rel(cloudfront, static_assets, "Reads public content from", "HTTPS and OAC")
    Rel(alb, api, "Distributes requests to", "HTTPS")
    Rel(api, identity, "Validates access tokens from", "OIDC and JWT")
    Rel(api, aurora, "Commits transactions and outbox", "TLS and PostgreSQL")
    Rel(api, carts, "Reads and writes carts", "Private AWS API")
    Rel(api, cache, "Caches product reads", "TLS")
    Rel(api, secrets, "Retrieves rotating credentials from", "IAM and AWS API")
    Rel(publisher, aurora, "Reads committed unpublished events from", "TLS and PostgreSQL")
    Rel(publisher, events, "Publishes OrderCreated to", "SNS API")
    Rel(events, consumers, "Delivers independent consumer events to", "SQS event source")
    Rel(events, dlqs, "Moves exhausted consumer messages to", "SQS redrive")
    Rel(consumers, payment_provider, "Charges with a stable idempotency key", "HTTPS")
    Rel(api, erp, "Exchanges approved records with", "Dual-tunnel VPN")
    Rel(api, invoices, "Stores invoices and creates short-lived downloads for", "S3 API")
    Rel(aurora, dr_aurora, "Replicates changes to", "Aurora Global Database")
    Rel(carts, dr_carts, "Replicates records to", "DynamoDB Global Tables")
    Rel(static_assets, dr_files, "Replicates object versions to", "S3 CRR")
    Rel(invoices, dr_files, "Replicates object versions to", "S3 CRR")
    Rel(route53, dr_alb, "Fails API traffic over to", "Health-checked DNS")
    Rel(dr_alb, dr_api, "Distributes recovery traffic to", "HTTPS")
    Rel(dr_api, dr_aurora, "Uses after database promotion", "TLS and PostgreSQL")

    UpdateElementStyle(customer, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#4a5a8a")
    UpdateElementStyle(identity, $fontColor="#c9d1d9", $bgColor="#1a1a1a", $borderColor="#8b949e")
    UpdateElementStyle(payment_provider, $fontColor="#c9d1d9", $bgColor="#1a1a1a", $borderColor="#8b949e")
    UpdateElementStyle(erp, $fontColor="#c9d1d9", $bgColor="#1a1a1a", $borderColor="#8b949e")
    UpdateElementStyle(route53, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(cloudfront, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(static_assets, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(alb, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(api, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(publisher, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(consumers, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(aurora, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(carts, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(cache, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(events, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(dlqs, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(invoices, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(secrets, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(observability, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(budgets, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(dr_alb, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(dr_api, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(dr_aurora, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(dr_carts, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")
    UpdateElementStyle(dr_files, $fontColor="#c9d1d9", $bgColor="#2a2a2a", $borderColor="#8b949e")

    UpdateRelStyle(customer, route53, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(route53, cloudfront, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(route53, alb, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(cloudfront, static_assets, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(alb, api, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(api, identity, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(api, aurora, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(api, carts, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(api, cache, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(api, secrets, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(publisher, aurora, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(publisher, events, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(events, consumers, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(events, dlqs, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(consumers, payment_provider, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(api, erp, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(api, invoices, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(aurora, dr_aurora, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(carts, dr_carts, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(static_assets, dr_files, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(invoices, dr_files, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(route53, dr_alb, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(dr_alb, dr_api, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(dr_api, dr_aurora, $textColor="#c9d1d9", $lineColor="#8b949e")
```

<details>
<summary>Architecture breakdown — services, technology stack and AWS infrastructure</summary>

### Application services

- **Storefront** — Product browsing, cart, checkout and order history.
  - **Tech stack:** React, TypeScript, static SPA.
  - **AWS resources:** S3 frontend bucket, CloudFront distribution, Origin Access Control (OAC), WAF, ACM, Route 53.
- **Store API** — Catalog, cart, order placement, invoice authorization and ERP integration.
  - **Tech stack:** ASP.NET Core, EF Core/Npgsql, AWS SDK for .NET, JWT bearer authentication.
  - **AWS resources:** ECS Fargate service and task definitions, ECR, ALB target group, task IAM role, Aurora, DynamoDB, ElastiCache, S3, Secrets Manager, CloudWatch.
- **Outbox Publisher** — Reads committed outbox records and reliably publishes order events.
  - **Tech stack:** .NET Lambda function (scheduled by EventBridge) or .NET BackgroundService on ECS Fargate; Npgsql and AWS SDK for .NET.
  - **AWS resources:** Lambda and EventBridge schedule, or ECS service/task definition and ECR; Aurora, SNS FIFO topic, IAM execution/task role, Secrets Manager, CloudWatch.
- **Payment Consumer** — Charges the external payment provider using a stable idempotency key and records payment status.
  - **Tech stack:** .NET Lambda, HttpClient, EF Core/Npgsql, AWS SDK for .NET.
  - **AWS resources:** Lambda, dedicated SQS FIFO queue and FIFO DLQ, Aurora, DynamoDB, Secrets Manager, IAM role, CloudWatch, NAT Gateway for provider access.
- **Inventory Consumer** — Updates inventory independently of the payment and notification consumers.
  - **Tech stack:** .NET Lambda, EF Core/Npgsql, AWS SDK for .NET.
  - **AWS resources:** Lambda, dedicated SQS FIFO queue and FIFO DLQ, Aurora, Secrets Manager, IAM role, CloudWatch.
- **Notification Consumer** — Sends order confirmations and status notifications.
  - **Tech stack:** .NET Lambda, AWS SDK for .NET.
  - **AWS resources:** Lambda, dedicated SQS FIFO queue and FIFO DLQ, Amazon SES (proposed email provider), IAM role, CloudWatch.
- **Customer Identity** — Registers/authenticates customers and issues access tokens.
  - **Tech stack:** OAuth 2.0, OpenID Connect, JWT.
  - **AWS resources:** Cognito user pool, app client and hosted login domain.
- **ERP Integration** — Exchanges approved records with the on-premises ERP from the Store API.
  - **Tech stack:** ASP.NET Core integration adapter; ERP-specific protocol/API.
  - **AWS resources:** ECS task, Site-to-Site VPN, virtual private gateway, customer gateway resource, VPC route tables.

### Managed AWS services

- **Route 53** — DNS and regional failover; hosted zone, alias/failover records and health evaluation.
- **CloudFront + WAF** — CDN caching and web filtering; distribution, cache behaviors, OAC, WAF web ACL and ACM certificate.
- **Application Load Balancer** — HTTPS termination and API load balancing; ALB, HTTPS listener, regional ACM certificate, WAF web ACL, IP target group and health checks.
- **Aurora PostgreSQL** — ACID orders, payments, inventory, catalog and transactional outbox; Multi-AZ writer/reader cluster, DB subnet group, parameter groups, automated backups/PITR, Aurora Global Database.
- **DynamoDB** — Carts and idempotency records; on-demand tables, TTL for expiring records, PITR, global table replicas.
- **ElastiCache** — Product read cache; Valkey or Redis-compatible replication group, Multi-AZ automatic failover, cache subnet group, TLS.
- **S3** — Frontend assets, product images and private invoice PDFs; separate frontend/image and invoice buckets (or separate frontend and image buckets), Block Public Access, bucket policies, versioning, cross-region replication (CRR), lifecycle rules and SSE-KMS for invoices. Invoice access uses short-lived presigned URLs after API authorization.
- **SNS + SQS** — Order-event fan-out, independent consumer processing and retry isolation; SNS FIFO topic, three FIFO subscriptions/queues, three FIFO DLQs, redrive policies, queue policies and Lambda event source mappings.
- **Secrets Manager + KMS** — Rotating database credentials and encryption at rest; application-user secrets, rotation configuration, KMS keys and key policies.
- **CloudWatch + X-Ray** — Operational visibility; log groups, metrics, alarms, dashboards and distributed traces.
- **CloudTrail + AWS Config** — API audit and configuration compliance; trail, audit log bucket, configuration recorder and rules.
- **AWS Budgets + Cost Anomaly Detection** — Spending visibility; budgets, anomaly monitors and alert subscriptions.

### AWS infrastructure resources

- **Regions and availability zones:** One primary and one warm-standby region; at least two AZs per region.
- **VPCs:** Separate production and recovery VPCs with non-overlapping CIDR ranges, VPC DNS support and DNS hostnames enabled.
- **Subnets (per region):**
  - Two public subnets: internet-facing ALB and NAT Gateways.
  - Two private application subnets: Fargate task ENIs and VPC-connected Lambda functions; no public IP addresses.
  - Two isolated data subnets: Aurora and ElastiCache; no default internet route.
- **Internet Gateway (IGW):** Internet connectivity for public subnets.
- **NAT Gateways and Elastic IPs (EIP):** One public NAT Gateway per AZ for resilient outbound internet access from private workloads (e.g. the payment provider).
- **Route tables:** Public default route to IGW; private application default route to the AZ-local NAT Gateway; isolated data routes limited to private networks; ERP routes via the VPN gateway.
- **VPC endpoints:** Gateway endpoints for S3 and DynamoDB; interface endpoints as needed for ECR API/Docker registry, Secrets Manager, SNS, SQS and CloudWatch Logs. Interface endpoints have private DNS and endpoint security groups.
- **Security groups (SGs):**
  - ALB SG: inbound HTTPS (443) from clients; outbound HTTPS to the API SG.
  - API SG: inbound HTTPS only from the ALB SG; outbound to authorized database/cache/endpoints and required integrations.
  - Worker SGs: no public inbound access; outbound to authorized databases/endpoints and the payment provider as needed.
  - Aurora SG: inbound PostgreSQL (5432) only from authorized application/worker SGs.
  - ElastiCache SG: inbound cache port (6379) only from authorized application SGs.
  - VPC endpoint SG: inbound HTTPS (443) from authorized application/worker SGs.
- **Network ACLs:** Subnet-level stateless filtering; allow required traffic and response ports.
- **ENIs:** Private network interfaces for Fargate tasks, VPC-connected Lambda functions, interface endpoints and other VPC resources.
- **ECS infrastructure:** ECS cluster, Fargate services, task definitions, ECR repositories, Application Auto Scaling policies and ECS task execution roles.
- **Block storage (EBS):** No separate EBS volumes required for the proposed stateless Fargate tasks, which use ephemeral storage. Aurora storage is managed by AWS; persistent application files use S3.
- **IAM:** Separate least-privilege ECS task roles, ECS task execution roles, Lambda execution roles, resource policies and replication roles.
- **Hybrid connectivity:** AWS Site-to-Site VPN connection with two IPsec tunnels, virtual private gateway and customer gateway; route propagation or static routes for approved ERP networks.
- **Certificates:** CloudFront ACM certificate in us-east-1; ALB ACM certificate in each deployed region. ACM renews eligible managed certificates.
- **Disaster recovery:** Pre-deployed recovery ALB/ECS, Aurora Global Database secondary, DynamoDB replicas, destination S3 buckets and ECR replication; provision regional secrets/keys, queues, workers, cache, VPN and authentication recovery before failover. Activate consumers only in the active region and replay/reconcile unfinished orders from durable business state because SQS queue contents do not automatically replicate between regions.

> S3, DynamoDB, SNS, SQS and other regional managed services are outside the application VPC; VPC endpoints provide private access. In the diagram, their deployment grouping is logical, not physical subnet placement.

</details>

## Requirement coverage

| Area | Design and rationale |
| --- | --- |
| **Compute and scaling — 15** | Fargate runs at least two API tasks across two AZs. ALB target tracking scales tasks to 2,000 RPS; Lambda scales consumers. A short load test confirms task/database sizing. |
| **Networking — 15** | Public ALB subnets, private app subnets, and isolated data subnets are repeated across two AZs. Database has no public route. VPC endpoints/private security groups keep AWS traffic private. Dual-tunnel Site-to-Site VPN connects ERP. |
| **Data and storage — 15** | Aurora handles ACID orders/payments. DynamoDB owns durable carts with TTL. ElastiCache caches product reads. S3/CloudFront serve international images; private S3 serves invoices through short-lived presigned URLs. |
| **Messaging — 15** | API commits `Order + OutboxEvent` atomically. Publisher sends `OrderCreated` to SNS FIFO, then independent payment, inventory, and notification SQS FIFO queues. Each queue has retries and a DLQ. Consumers use event/payment IDs as idempotency keys. |
| **Security — 15** | HTTPS through ACM; WAF at CloudFront/ALB; Cognito JWT validation; IAM task roles; Secrets Manager rotation; KMS encryption; private S3; and no raw payment-card storage. |
| **HA and recovery — 15** | Multi-AZ services survive an AZ loss. Aurora Global Database, DynamoDB global tables, S3 CRR, replicated images, a warm ECS/ALB stack, and Route 53 failover provide regional recovery. Aurora PITR and S3 versioning cover accidental deletion. |
| **Monitoring and cost — 10** | CloudWatch alarms cover 5xx/latency, tasks, replication lag, queue age/backlog, DLQs, and Lambda errors. X-Ray supplies traces; CloudTrail/Config track changes. Budgets and Cost Anomaly Detection send cost alerts. |

## Key runtime flow

1. Customer authenticates through Cognito and calls the API over HTTPS.
2. The API commits the order and an outbox event in one Aurora transaction.
3. The publisher reads committed events and publishes `OrderCreated`.
4. SNS FIFO fans out to three SQS FIFO queues.
5. Payment uses the stable order/payment ID as the provider idempotency key.
6. Exhausted messages move to the consumer DLQ and create an alert.

## Availability and recovery targets

- **AZ failure:** automatic; ALB/ECS/Aurora/cache run across two AZs.
- **RPO:** less than 5 minutes, enforced through global replication and monitored lag.
- **RTO:** less than 30 minutes, using pre-deployed warm infrastructure and Route 53 failover.
- **Deletion recovery:** Aurora/DynamoDB PITR and S3 version restoration.
- **Proof:** run a timed region-failover and restore exercise before approval.

## Cost choices

- Fargate, Lambda, and DynamoDB on-demand avoid idle servers.
- Maintain only the minimum multi-AZ API capacity and a small warm DR fleet.
- Cache public assets and catalog reads through CloudFront and ElastiCache.
- Apply S3 lifecycle policies.
- Use Budgets/Cost Anomaly Detection for notification; use SCPs only when policy must block a spend source.

## Reviewer acceptance evidence

| Evidence | Pass condition |
| --- | --- |
| Load test | 2,000 RPS within the agreed latency/error limit |
| AZ test | Continued service and automatic database failover |
| Message test | Other consumers continue while one queue is paused; oldest-message alarm fires |
| DLQ test | Poison message lands in the correct DLQ and can be safely redriven |
| Duplicate test | Replaying the same event cannot create a second payment |
| Restore test | A deleted database record and S3 object are recoverable |
| Region test | Promote DR, shift DNS, and complete a transaction with RPO < 5 and RTO < 30 minutes |
| Security test | Public database/S3 access, invalid JWT, and unauthorized invoice access are rejected |
| Cost test | Budget or anomaly notification reaches the responsible owner |

## Submission checklist

- [x] Architecture diagram.
- [x] Service choices and rationale.
- [x] VPC, subnet, and AZ configuration.
- [x] Communication and failure flows.
- [x] Scaling strategy.
- [x] Authentication and security strategy.
- [x] Backup, replication, and DR strategy.
- [x] Cost optimization.
