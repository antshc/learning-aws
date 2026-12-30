# E-commerce Platform Alternative Solution

## Purpose

This is a 20–30 minute, reviewer-oriented target design for the [e-commerce platform exercise](./01-e-commerce-platform.md). It addresses the gaps in [the architecture review](./01-e-commerce-platform-review.md) without expanding into implementation detail.

## Executive decision

Use a low-management, Multi-AZ AWS architecture with:

- ECS Fargate for the ASP.NET Core API and a separate continuously running .NET outbox publisher.
- Aurora PostgreSQL for transactional orders and payments.
- DynamoDB for carts and idempotency records.
- S3 and CloudFront for frontend assets and images.
- Choreography Saga for asynchronous order fulfillment; SNS FIFO and four independent SQS FIFO queues for inventory, payment, order state and notification.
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
                Container(publisher, "Outbox Publisher", ".NET BackgroundService on ECS Fargate", "Continuously polls and publishes committed order events")
                Container(consumers, "Saga Consumers", "4 AWS Lambda functions", "Inventory, payment, order state, and notification handlers")
            }
            Deployment_Node(data_tier, "Isolated Data Subnets - 2 AZs", "Private subnets", "Accessible only through service security groups") {
                ContainerDb(aurora, "Transactional Database", "Aurora PostgreSQL Multi-AZ", "Orders, payments, inventory, products, and transactional outbox")
                ContainerDb(carts, "Carts and Idempotency", "DynamoDB", "Durable cart and duplicate-payment protection records")
                ContainerDb(cache, "Product Cache", "ElastiCache Multi-AZ", "Frequently accessed product information")
            }
            Deployment_Node(integration_tier, "Managed Integration Tier", "Regional AWS services", "Durable events, files, secrets, and operations") {
                ContainerQueue(events, "Saga Event Routing", "SNS FIFO + 4 SQS FIFO queues", "Event-type subscriptions and separate consumer backlogs")
                ContainerQueue(dlqs, "Delivery and Consumer DLQs", "8 SQS FIFO DLQs", "Isolate SNS delivery and consumer processing failures")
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
    Rel(publisher, events, "Publishes committed saga events to", "SNS API")
    Rel(events, consumers, "Routes subscribed business events to", "SQS event source")
    Rel(consumers, aurora, "Commits business state and outgoing saga events", "TLS and PostgreSQL")
    Rel(consumers, carts, "Coordinates payment and refund idempotency", "Private AWS API")
    Rel(events, dlqs, "Redrives undeliverable and exhausted messages to", "SNS and SQS redrive")
    Rel(consumers, payment_provider, "Charges or refunds with stable operation keys", "HTTPS")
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
    UpdateRelStyle(consumers, aurora, $textColor="#c9d1d9", $lineColor="#8b949e")
    UpdateRelStyle(consumers, carts, $textColor="#c9d1d9", $lineColor="#8b949e")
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
  - **Tech stack:** .NET Worker Service (`BackgroundService`), Npgsql and AWS SDK for .NET.
  - **AWS resources:** Dedicated ECS Fargate service (two small tasks across two AZs), task definition, ECR, Aurora, SNS FIFO topic, IAM task/execution roles, Secrets Manager, CloudWatch. No ALB required.
  - **Rationale:** Continuous polling gives predictable, low publishing latency for an interactive checkout and reuses the existing ECS cluster. Claim pending records using short database transactions and expiring leases; retry with the same event ID and mark published only after SNS acknowledges.
- **Payment Consumer** — Charges only after inventory reservation; refunds a paid order on definitive inventory commit rejection; persists outcome and saga event.
  - **Tech stack:** .NET Lambda, HttpClient, EF Core/Npgsql, AWS SDK for .NET, AWS.Lambda.Powertools.Idempotency.
  - **AWS resources:** Lambda, dedicated SQS FIFO queue and FIFO DLQ, Aurora, DynamoDB, Secrets Manager, IAM role, CloudWatch, NAT Gateway for provider access.
- **Inventory Consumer** — Reserves inventory on order creation, finalizes after payment succeeds, releases after payment decline or confirmed refund; persists the outcome and saga event.
  - **Tech stack:** .NET Lambda, EF Core/Npgsql, AWS SDK for .NET.
  - **AWS resources:** Lambda, dedicated SQS FIFO queue and FIFO DLQ, Aurora, Secrets Manager, IAM role, CloudWatch.
- **Order State Consumer** — Reacts to saga events to update order status and publishes terminal OrderConfirmed/OrderCancelled events; does not orchestrate other participants.
  - **Tech stack:** .NET Lambda, EF Core/Npgsql, AWS SDK for .NET.
  - **AWS resources:** Lambda, dedicated SQS FIFO queue and FIFO DLQ, Aurora, Secrets Manager, IAM role, CloudWatch.
- **Notification Consumer** — Sends confirmations or cancellations only after a terminal order event.
  - **Tech stack:** .NET Lambda, AWS SDK for .NET.
  - **AWS resources:** Lambda, dedicated SQS FIFO queue and FIFO DLQ, Amazon SES (proposed email provider), IAM role, CloudWatch.
- **Customer Identity** — Registers/authenticates customers and issues access tokens.
  - **Tech stack:** OAuth 2.0, OpenID Connect, JWT.
  - **AWS resources:** Cognito user pool, app client and hosted login domain.
- **ERP Integration** — Exchanges approved records with the on-premises ERP from the Store API.
  - **Tech stack:** ASP.NET Core integration adapter; ERP-specific protocol/API.
  - **AWS resources:** ECS task, Site-to-Site VPN, virtual private gateway, customer gateway resource, VPC route tables.

**Compute rationale:** ECS Fargate is selected for the continuously polling outbox publisher. Lambda is selected for the four event-driven SQS consumers: independent scaling, short invocations and no idle worker tasks. A scheduled Lambda publisher would be better for infrequent, delay-tolerant workloads but is not part of this design.

### Managed AWS services

- **Route 53** — DNS and regional failover; hosted zone, alias/failover records and health evaluation.
- **CloudFront + WAF** — CDN caching and web filtering; distribution, cache behaviors, OAC, WAF web ACL and ACM certificate.
- **Application Load Balancer** — HTTPS termination and API load balancing; ALB, HTTPS listener, regional ACM certificate, WAF web ACL, IP target group and health checks.
- **Aurora PostgreSQL** — ACID orders, payments/refunds, inventory reservations, catalog, processed-event ledger and transactional outbox; Multi-AZ writer/reader cluster, DB subnet group, parameter groups, automated backups/PITR, Aurora Global Database.
- **DynamoDB** — Separate carts and Powertools payment/refund-idempotency tables; on-demand capacity, TTL for expiring records, PITR, global table replicas.
- **ElastiCache** — Product read cache; Valkey or Redis-compatible replication group, Multi-AZ automatic failover, cache subnet group, TLS.
- **S3** — Frontend assets, product images and private invoice PDFs; separate frontend/image and invoice buckets (or separate frontend and image buckets), Block Public Access, bucket policies, versioning, cross-region replication (CRR), lifecycle rules and SSE-KMS for invoices. Invoice access uses short-lived presigned URLs after API authorization.
- **SNS + SQS** — Order-event fan-out, independent consumer processing and retry isolation; SNS FIFO topic, four event-type-filtered FIFO subscriptions/queues, four subscription delivery DLQs and four consumer processing DLQs (FIFO), redrive policies, queue policies and Lambda event source mappings.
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
- **Disaster recovery:** Pre-deployed recovery ALB/ECS, Aurora Global Database secondary, DynamoDB replicas, destination S3 buckets and ECR replication; provision regional secrets/keys, queues, workers, cache, VPN and authentication recovery before failover. Run the outbox publisher and consumers only in the active region; pre-provision the recovery publisher service with desired count zero and activate it after database promotion, then replay/reconcile unfinished orders from durable business state because SQS queue contents do not automatically replicate between regions.

> S3, DynamoDB, SNS, SQS and other regional managed services are outside the application VPC; VPC endpoints provide private access. In the diagram, their deployment grouping is logical, not physical subnet placement.

</details>

## Requirement coverage

| Requirement | Coverage |
| --- | --- |
| Normal traffic: 200 requests/sec. | At least two ECS Fargate API tasks across two AZs behind ALB; load-test baseline task and Aurora sizing. |
| Peak traffic: 2,000 requests/sec. | ALB distributes traffic across scaled ECS tasks; validate 2,000 RPS, latency, errors and database capacity under load. |
| Automatically scale based on demand. | ECS API scaling by ALB requests per target or CPU; publisher scales independently by outbox backlog/age (bounded by DB capacity); Lambda consumers scale with SQS backlog; DynamoDB on-demand. |
| Minimize infrastructure management and idle costs. | Fargate and Lambda eliminate server management; keep minimum API and publisher tasks, scale Lambda consumers on demand, use on-demand DynamoDB and a small warm DR fleet. |
| Frontend and API accessible over HTTPS. | Route 53 resolves storefront to CloudFront and API to ALB. ACM certificates provide HTTPS; ALB forwards HTTPS to ECS. WAF filters public traffic. |
| Database must not be publicly accessible. | Aurora in isolated data subnets across two AZs; public access disabled; SG permits PostgreSQL only from authorized application and worker SGs. |
| Backend services communicate privately. | Private Fargate/Lambda ENIs, internal VPC routes, service SGs and VPC endpoints; IAM task/execution roles restrict AWS API access. |
| On-premises ERP system requires encrypted connectivity to AWS. | Site-to-Site VPN with two IPsec tunnels, virtual private gateway and ERP-specific routes; restrict access to approved networks. |
| Database credentials must be securely stored and rotated. | Secrets Manager application-user secret encrypted with KMS; rotation configuration updates PostgreSQL credentials; applications refresh cached secrets. |
| Orders and payments require relational transactions. | Aurora PostgreSQL ACID transactions via EF Core/Npgsql; each saga participant commits owned state and outgoing event atomically. External charges/refunds use provider idempotency. |
| Shopping carts require fast key-based access. | DynamoDB partition key e.g. customer/cart ID; on-demand capacity, TTL for expiring carts and PITR. |
| Product images must load quickly for international customers. | Private S3 origin accessed through CloudFront OAC; edge-cache images near customers with cache-control and versioned URLs. |
| Frequently accessed product information should be cached. | ElastiCache Valkey/Redis-compatible cache-aside for catalog reads; TTL and invalidation on product updates. |
| Orders must be processed asynchronously. | ECS outbox publisher sends committed saga events to SNS FIFO; Lambda handlers advance the choreography asynchronously; API returns after initial commit. |
| Payment, inventory and notification services must process order events independently. | SNS FIFO event-type routing to four dedicated SQS FIFO queues; independent Lambda concurrency, retries and DLQs. Business dependencies are expressed by events, not direct calls. |
| Failed messages must be recoverable. | SQS visibility timeout and retry/redrive; FIFO DLQ per consumer and per SNS subscription; CloudWatch alarms and controlled replay after fixing delivery or processing failures. |
| Duplicate messages must not result in duplicate payments. | Stable PaymentId for charges and separate RefundId for refunds; Powertools/DynamoDB handle concurrent retries; Aurora retains outcomes. Reconcile uncertain provider outcomes before unsafe retries. |
| Survive an Availability Zone failure automatically. | ALB and ECS across two AZs; Aurora failover to reader in another AZ; ElastiCache Multi-AZ failover and AZ-local NAT Gateways. |
| Recover from an entire region failure. | Warm DR VPC and ALB/ECS; promote Aurora secondary, activate regional publisher and consumers, use replicated DynamoDB/S3 data and shift API DNS via Route 53. |
| **RPO:** Maximum 5 minutes. | Aurora Global Database, DynamoDB Global Tables and S3 CRR; monitor lag and retain replayable outbox events. Async replication does not guarantee 5 minutes; validate in DR tests. |
| **RTO:** Maximum 30 minutes. | Pre-deploy warm application, networking and regional dependencies; promote data tier, scale tasks, activate workers, restore authentication and shift DNS; test end-to-end recovery time. |
| Recover accidentally deleted database records and files. | Aurora and DynamoDB PITR restore into separate resources to recover records; S3 versioning restores prior object versions. |
| Monitor application errors and performance. | CloudWatch logs, metrics, dashboards and alarms for API 5xx/latency, ECS CPU/memory, outbox backlog/oldest unpublished event age, overdue saga states, unresolved payments/refunds, Lambda errors and database health; X-Ray traces. |
| Alert administrators about growing message backlogs. | CloudWatch alarms on SQS oldest-message age, visible-message count and DLQ depth; SNS alerts administrators. |
| Track AWS infrastructure changes. | CloudTrail records AWS API activity; AWS Config tracks resource configuration changes and compliance. |
| Receive alerts when monthly spending exceeds the budget. | AWS Budgets sends actual/forecast threshold notifications; Cost Anomaly Detection alerts on unusual spend. |

## Key runtime flow

1. Customer authenticates through Cognito and calls the API over HTTPS.
2. The API generates a stable payment ID and commits the order, pending payment and outbox event in one Aurora transaction.
3. The dedicated ECS publisher continuously polls and claims committed outbox records, publishes `OrderCreated` with a stable event ID, then marks each record published after SNS acknowledges it.
4. Inventory Lambda reserves stock and emits InventoryReserved or InventoryRejected.
5. Payment Lambda charges only on InventoryReserved; inventory finalizes after PaymentSucceeded or releases after PaymentDeclined. A definitive post-payment inventory rejection triggers a refund, then release.
6. Order State Lambda applies event-driven transitions and emits OrderConfirmed or OrderCancelled only after fulfillment or compensation completes; Notification Lambda sends the corresponding email.
7. Failed deliveries or exhausted processing attempts move to the corresponding DLQ and create an alert; uncertain charges/refunds remain pending reconciliation.

**Cross-cutting concepts:**

- [Transactional Outbox](./01-e-commerce-platform-transactional-outbox.md) — atomic event creation, ECS publisher, PostgreSQL claims and leases, retries, retention and failure recovery sequence.
- [Payment Idempotency](./01-e-commerce-platform-payment-idempotency.md) — payment identity, Powertools-managed locking, TTL, external provider deduplication and failure recovery sequence.

## Order processing — Choreography Saga

Reserve stock before charging; confirm only after payment succeeds and the reservation is finalized. There is no central saga orchestrator: each participant reacts to business events and commits its own state change and outgoing event in Aurora using the shared transactional outbox.

<details>
<summary>Saga swimlane — success, rejection and compensation</summary>

Every labelled event handoff is an asynchronous outbox → SNS FIFO → dedicated SQS FIFO queue delivery, not a direct Lambda call. The Order State Lambda also consumes the intermediate events to maintain the order's status; see the state diagram below.

```mermaid
%%{init: {'themeVariables': {'lineColor': '#8b949e'}}}%%
%% diagram-id: ecommerce-order-choreography-swimlane
swimlane-beta TB
  accTitle: Order choreography saga
  accDescr: Owners of inventory reservation, payment, order confirmation and compensation. Every cross-lane event travels through the outbox and SNS/SQS.
  subgraph api [Store API - ECS]
    start([Checkout submitted])
    create["1 - Commit order, payment ID and outbox"]
  end
  subgraph inventory [Inventory Lambda]
    reserve["2 - Reserve available stock"]
    hasStock{"3 - Stock reserved?"}
    finalize["6 - Finalize reservation"]
    canCommit{"7 - Inventory committed?"}
    releaseDecline["5a.1 - Release reservation"]
    releaseRefund["7a.3 - Release reservation"]
  end
  subgraph payment [Payment Lambda]
    charge["4 - Charge with stable PaymentId"]
    outcome{"5 - Payment outcome?"}
    reviewCharge([Retry or reconcile; keep reservation])
    refund["7a.1 - Refund with stable RefundId"]
    refunded{"7a.2 - Refund confirmed?"}
    reviewRefund([Retry or reconcile; do not cancel])
  end
  subgraph orders [Order State Lambda]
    reject["3a.1 - Cancel order"]
    cancelDecline["5a.2 - Cancel order"]
    confirm["8 - Confirm order"]
    cancelRefund["7a.4 - Cancel order"]
  end
  subgraph notification [Notification Lambda]
    notifyReject["3a.2 - Send cancellation"]
    notifyDecline["5a.3 - Send cancellation"]
    notifySuccess["9 - Send confirmation"]
    notifyRefund["7a.5 - Send cancellation"]
    rejected([Cancelled])
    declined([Cancelled])
    complete([Confirmed])
    compensated([Cancelled])
  end

  start --> create -->|OrderCreated| reserve --> hasStock
  hasStock -->|InventoryReserved| charge --> outcome
  outcome -->|PaymentSucceeded| finalize --> canCommit
  canCommit -->|InventoryCommitted| confirm -->|OrderConfirmed| notifySuccess --> complete
  hasStock -->|InventoryRejected| reject -->|OrderCancelled| notifyReject --> rejected
  outcome -->|PaymentDeclined| releaseDecline -->|InventoryReleased| cancelDecline -->|OrderCancelled| notifyDecline --> declined
  outcome -->|Unknown or transient| reviewCharge
  canCommit -->|InventoryCommitRejected| refund --> refunded
  refunded -->|PaymentRefunded| releaseRefund -->|InventoryReleased| cancelRefund -->|OrderCancelled| notifyRefund --> compensated
  refunded -->|Not confirmed| reviewRefund
  classDef default fill:#242424,stroke:#8b949e,color:#c9d1d9,stroke-width:1px
```

</details>

<details>
<summary>Order state-transition diagram</summary>

The Store API creates the order in `PendingInventory`. The Order State Lambda applies subsequent transitions in Aurora. `Confirmed` and `Cancelled` are terminal business states.

```mermaid
%%{init: {'themeVariables': {'lineColor': '#8b949e'}}}%%
%% diagram-id: ecommerce-order-saga-state-transitions
stateDiagram-v2
    accTitle: Order saga state transitions
    accDescr: Business order states for success, inventory rejection, payment decline and refund compensation.
    direction TB
    [*] --> PendingInventory: OrderCreated
    PendingInventory --> PendingPayment: InventoryReserved
    PendingInventory --> Cancelled: InventoryRejected
    PendingPayment --> PendingInventoryCommit: PaymentSucceeded
    PendingPayment --> PendingInventoryRelease: PaymentDeclined
    PendingInventoryCommit --> Confirmed: InventoryCommitted
    PendingInventoryCommit --> PendingRefund: InventoryCommitRejected
    PendingRefund --> PendingInventoryRelease: PaymentRefunded
    PendingInventoryRelease --> Cancelled: InventoryReleased
    Confirmed --> [*]
    Cancelled --> [*]
```

Transient errors, unknown payment/refund outcomes and exhausted retries do not advance the saga to a terminal state. Keep the current pending state and reservation, retry or reconcile, and alert on overdue orders. An order awaiting compensation stays pending until the release (and refund, if required) is confirmed.

</details>

### Event routing

Use one SNS FIFO topic and four SQS FIFO queues, with a subscription filter on the EventType message attribute per queue. Each subscription has its own delivery DLQ; each consumer queue has its own processing DLQ. All events carry `EventId`, `OrderId`, `EventType`, a per-order sequence and relevant business IDs. Use `OrderId` as MessageGroupId and `EventId` as MessageDeduplicationId.

| Event | Producer | Subscribed Lambda consumers |
| --- | --- | --- |
| `OrderCreated` | Store API | Inventory |
| `InventoryReserved` | Inventory | Payment, Order State |
| `InventoryRejected` | Inventory | Order State, Payment (close unattempted payment) |
| `PaymentSucceeded` | Payment | Inventory, Order State |
| `PaymentDeclined` | Payment | Inventory, Order State |
| `InventoryCommitted` | Inventory | Order State |
| `InventoryCommitRejected` | Inventory | Payment, Order State |
| `PaymentRefunded` | Payment | Inventory, Order State |
| `InventoryReleased` | Inventory | Order State |
| `OrderConfirmed`, `OrderCancelled` | Order State | Notification |

### Consistency and compensation

- **Local transactions:** Inventory reserves/finalizes/releases stock atomically; Payment persists the provider outcome and its outbox event; Order State validates and persists status changes and publishes terminal events. Each participant owns its business state; the shared Aurora database does not imply a distributed transaction with the payment provider.
- **Business rejections:** Insufficient stock cancels without charging. A definitive payment decline releases the reservation before cancellation. If a paid order cannot be fulfilled (definitive inventory commit rejection, before stock is committed), refund the charge and release the reservation before cancellation.
- **Technical failures:** Retry or redrive from DLQ; a timeout is not a decline or refund failure. If a payment/refund outcome cannot be established, retain the pending state and reconcile against the provider. Do not refund or release stock based on a timeout alone.
- **Idempotency:** Use a stable PaymentId for charges and a separate RefundId, persisted once against the original charge before calling the provider, for a full compensating refund; both are guarded by Powertools and provider idempotency. Inventory and Order State use a transactional processed-event ledger (unique consumer + EventId) and guarded state transitions; notification tracks terminal event delivery independently.
- **Event ordering:** Allocate per-order sequence numbers in the same Aurora transaction as event creation; claim only the earliest unpublished event for each order. FIFO preserves publication order, not creation order. Retried/stale events must not regress business state; defer and reconcile an event whose required prior state is missing (sequence gaps can be normal with subscription filters).
- **Recovery:** Monitor outbox lag, queue age, unresolved charges/refunds, overdue saga states and DLQs. Fence the former region, promote Aurora, replay retained events/reconcile unfinished state and activate the four regional consumers.

## Availability and recovery targets

- **AZ failure:** automatic; ALB/ECS/Aurora/cache run across two AZs.
- **RPO:** target maximum 5 minutes; monitor global replication lag and validate via recovery tests.
- **RTO:** less than 30 minutes, using pre-deployed warm infrastructure and Route 53 failover.
- **Deletion recovery:** Aurora/DynamoDB PITR and S3 version restoration.
- **Proof:** run a timed region-failover and restore exercise before approval.

## Cost choices

- Fargate removes server management; Lambda consumers and on-demand DynamoDB avoid idle consumer capacity. The continuously polling publisher requires a small always-running ECS service.
- Maintain only minimum multi-AZ API and publisher capacity and a small warm DR fleet.
- Cache public assets and catalog reads through CloudFront and ElastiCache.
- Apply S3 lifecycle policies.
- Use Budgets/Cost Anomaly Detection for notification; use SCPs only when policy must block a spend source.

## Reviewer acceptance evidence

| Evidence | Pass condition |
| --- | --- |
| Load test | 2,000 RPS within the agreed latency/error limit |
| AZ test | Continued service and automatic database failover |
| Message test | Other consumers continue while one queue is paused; oldest-message alarm fires |
| DLQ test | Undeliverable and poison messages land in their respective delivery/processing DLQs and can be safely replayed |
| Duplicate test | Replaying events cannot create a second charge/refund or reserve/release stock twice |
| Saga success test | Reserve stock, charge, commit inventory, confirm order, trigger notification only after confirmation |
| Compensation test | Inventory rejection cancels without charging; payment decline releases stock; post-payment commit rejection refunds then releases before cancellation |
| Uncertain payment/refund test | Timeouts or unresolved outcomes leave the order pending; replay reconciles without blind charging/refunding |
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
