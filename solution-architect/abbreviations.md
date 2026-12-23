# AWS Solution Architect — Abbreviations

Quick reference for abbreviations and common shorthand used across the [Solution Architect learning roadmap](../aws-learning-roadmap.md) and its eight chapters. AWS service names omit their Amazon/AWS brand prefix where appropriate.

| Abbreviation | Full name | Meaning and usage |
| --- | --- | --- |
| ACL | Access Control List | Rules controlling access to a resource or network; see NACL for subnet filtering. |
| ACM | AWS Certificate Manager | Provisions and manages TLS certificates for supported AWS endpoints. |
| ADR | Architecture Decision Record | Records the context, decision and rationale for a significant architecture choice. |
| AI | Artificial Intelligence | Computer systems performing tasks associated with human intelligence. |
| AKS | Azure Kubernetes Service | Azure-managed Kubernetes, comparable to AWS EKS. |
| ALB | Application Load Balancer | AWS load balancer for HTTP/HTTPS traffic and application-level routing. |
| API | Application Programming Interface | Defined interface through which software components communicate. |
| ARM | Azure Resource Manager | Azure management and infrastructure deployment platform. |
| AWS | Amazon Web Services | Amazon's cloud computing platform. |
| AZ | Availability Zone | Physically isolated infrastructure location within an AWS region. |
| CD | Continuous Delivery / Continuous Deployment | Automates deployment readiness or release to an environment. |
| CDK | Cloud Development Kit | Defines AWS infrastructure in code and synthesizes CloudFormation templates. |
| CDN | Content Delivery Network | Distributes content via edge locations to reduce latency; e.g., CloudFront. |
| CI | Continuous Integration | Automated building and validation of code changes. |
| CIDR | Classless Inter-Domain Routing | IP prefix notation that defines address ranges, e.g., 10.0.0.0/16. |
| CPU | Central Processing Unit | Executes instructions; vCPU describes virtualized compute capacity. |
| DB | Database | Stores and retrieves structured or unstructured data according to its model. |
| DBaaS | Database as a Service | Managed database platform, such as RDS. |
| DLQ | Dead-Letter Queue | Isolates failed messages for investigation and controlled reprocessing. |
| DNS | Domain Name System | Resolves names to network destinations; Route 53 provides managed DNS. |
| DR | Disaster Recovery | Restores workloads and data after severe disruption. |
| EBS | Elastic Block Store | Persistent block storage volumes primarily used by EC2. |
| EC2 | Elastic Compute Cloud | AWS virtual machine compute service. |
| ECR | Elastic Container Registry | Registry for container images and related artifacts. |
| ECS | Elastic Container Service | AWS-native container orchestration service. |
| EFS | Elastic File System | Managed shared NFS file storage. |
| EKS | Elastic Kubernetes Service | AWS-managed Kubernetes service. |
| ENI | Elastic Network Interface | Virtual network adapter in an AWS VPC subnet. |
| FIFO | First In, First Out | Ordering model; SQS FIFO queues preserve order within a message group. |
| HTTP | Hypertext Transfer Protocol | Application-level protocol for web requests and responses. |
| HTTPS | Hypertext Transfer Protocol Secure | HTTP carried over TLS. |
| IaC | Infrastructure as Code | Defines infrastructure through version-controlled code or templates. |
| IaaS | Infrastructure as a Service | Cloud infrastructure such as virtual compute, disks and networking. |
| IAM | Identity and Access Management | Manages AWS identities, roles and permissions. |
| IdP | Identity Provider | Authenticates users and provides identity assertions or tokens. |
| IOPS | Input/Output Operations Per Second | Measures the rate of storage read/write operations. |
| IP | Internet Protocol | Defines addressing and routing of network packets. |
| IPv4 | Internet Protocol version 4 | IP addressing using 32-bit addresses. |
| IPv6 | Internet Protocol version 6 | IP addressing using 128-bit addresses. |
| KMS | Key Management Service | Manages cryptographic keys and authorized key operations. |
| MAC | Media Access Control | Network interface identifier used for link-layer communication (MAC address). |
| MFA | Multi-Factor Authentication | Requires multiple independent authentication factors. |
| MTTR | Mean Time to Repair / Restore | Average time to repair or restore a service under a defined measurement. |
| NACL | Network Access Control List | Stateless subnet-level network traffic filtering in AWS. |
| NAT | Network Address Translation | Translates network addresses; a public NAT Gateway enables outbound IPv4 connectivity for private workloads. |
| NFS | Network File System | Protocol for accessing shared file systems over a network, used by EFS. |
| NIC | Network Interface Card | Physical or virtual network adapter connecting a workload to a network. |
| NLB | Network Load Balancer | AWS transport-layer load balancer for supported TCP/UDP workloads. |
| OAuth | OAuth authorization framework | Allows delegated access through access tokens; not an authentication protocol by itself. |
| OIDC | OpenID Connect | Identity/authentication layer built on OAuth 2.0. |
| OS | Operating System | System software that manages hardware, processes and application execution. |
| OSS | Open-Source Software | Software distributed under an open-source license. |
| OU | Organizational Unit | Logical grouping of AWS accounts and nested OUs for governance. |
| PaaS | Platform as a Service | Managed application or data platform that abstracts infrastructure operations. |
| PDF | Portable Document Format | Document file format, often stored as an S3 object. |
| PITR | Point-in-Time Recovery | Restores data to a supported earlier point in time. |
| PR | Pull Request | Proposed repository code change for review and validation. |
| RBAC | Role-Based Access Control | Assigns access through roles rather than individually to each user. |
| RDS | Relational Database Service | Managed relational database engines and infrastructure. |
| REST | Representational State Transfer | Architectural style for resource-oriented network APIs. |
| RPO | Recovery Point Objective | Maximum targeted acceptable data loss expressed as time. |
| RPS | Requests Per Second | Rate at which a system handles or receives requests. |
| RTO | Recovery Time Objective | Target maximum duration to restore a workload after disruption. |
| S3 | Simple Storage Service | AWS object storage organized into buckets and keys. |
| SaaS | Software as a Service | Hosted software application delivered as a service to end users. |
| SCP | Service Control Policy | AWS Organizations guardrail that limits available permissions but does not grant them. |
| SDK | Software Development Kit | Libraries and tools for developing applications and accessing services. |
| SLA | Service-Level Agreement | Service commitment, potentially specifying availability and remedies. |
| SLI | Service-Level Indicator | Measured service behavior, such as successful request percentage. |
| SLO | Service-Level Objective | Target for an SLI over a defined period. |
| SNS | Simple Notification Service | Managed publish/subscribe topic messaging and fan-out. |
| SQL | Structured Query Language | Language for interacting with relational data. |
| SQS | Simple Queue Service | Managed message queues for asynchronous work. |
| SSO | Single Sign-On | Enables access to multiple applications or accounts through one sign-in. |
| STS | Security Token Service | Issues temporary AWS security credentials. |
| TCP | Transmission Control Protocol | Connection-oriented transport protocol providing reliable, ordered byte streams. |
| TLS | Transport Layer Security | Cryptographic protocol protecting data in transit. |
| TTL | Time to Live | Duration or lifetime indicator; used for DNS caching, cache entries and expiring data. |
| UDP | User Datagram Protocol | Connectionless transport protocol without built-in guaranteed delivery or ordering. |
| UI | User Interface | Application interface through which users interact with a system. |
| vCPU | Virtual Central Processing Unit | A unit of virtual processor capacity. |
| VM | Virtual Machine | Virtualized computer with its own guest operating system. |
| VNet | Virtual Network | Azure virtual network, comparable to an AWS VPC. |
| VPC | Virtual Private Cloud | Logically isolated virtual network in AWS. |
| VPN | Virtual Private Network | Private network connection, typically established using an encrypted tunnel. |
| WAF | Web Application Firewall | Applies rules to web traffic to help filter unwanted HTTP requests. |
| WAN | Wide Area Network | Network linking geographically separated locations. |

## Related notation

- **p95** — 95th percentile: 95% of observed values are at or below this value; for example, request latency.
- **NoSQL** — non-relational database category, sometimes interpreted as “not only SQL”; DynamoDB is an example.
- **DDB** — informal shorthand for DynamoDB, a managed key-value and document database.

## References

- [Official AWS glossary](https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html)
- [AWS Solutions Architect learning roadmap](../aws-learning-roadmap.md)
