# 1. Cloud foundations

**Goal:** Understand AWS infrastructure, administrative boundaries, permissions and cloud economics before designing workloads.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| Region | A geographical area containing multiple physically separated Availability Zones, not a single building or data center. AZs in the same region are linked by redundant, low-latency private fiber networks. Regions are designed to operate independently of each other; select one based on latency, data residency, service availability and pricing. | Run a European application in the Frankfurt region (eu-central-1), with workloads spread across multiple local AZs. |
| Availability Zone (AZ) | One or more separate data centers within a region, with independent and redundant power, networking and connectivity infrastructure. Different AZs do not occupy the same data center; AWS separates them geographically, by distances of up to about 100 km, to reduce correlated failures while preserving low-latency communication. Deploying across AZs helps tolerate a data center or AZ outage. | An EC2 instance in each of two Frankfurt AZs, backed by separate physical facilities. |
| Data center | A physical facility containing server racks, storage, networking, cooling and power equipment. AWS runs customer workloads on physical servers within these facilities; a single AZ may contain multiple data centers, and an EC2 placement in an AZ does not normally let you select a specific building or rack. | Two EC2 instances in the same AZ can share a failure domain even if they run on different physical servers. |
| Edge location | A point of presence closer to users, used by services such as CloudFront to reduce latency. It is not a general-purpose application region. | Serve cached images to customers in another country. |
| AWS organization | A logical administrative hierarchy that groups AWS accounts under centralized governance and consolidated billing. It is not a physical infrastructure boundary; accounts still own their resources and can deploy across available regions. | A company groups its development, production and security accounts into a single organization. |
| Organization root | The top-level container for the organization's accounts and organizational units. Policies attached here can affect the entire member-account hierarchy; it is not the root user of an AWS account. | Apply a company-wide restriction to member accounts. |
| Organizational Unit (OU) | A logical grouping of accounts or other OUs that allows common administrative controls to be inherited by descendants. An OU does not host AWS resources directly. | Production OU contains order-service and payment-service accounts. |
| AWS account | A boundary for resource ownership, permissions, quotas and billing. Multiple accounts reduce blast radius and separate workloads. | Separate production, development and security accounts. |
| Management account | The single account responsible for overall organization administration and consolidated payment. It can create or invite accounts, delegate supported administration and manage organization policies. Keep ordinary workloads in member accounts because SCPs do not restrict the management account. | Central platform team administers the organization. |
| Member account | A separate AWS account belonging to the organization. It retains its own resources and identity configuration while being subject to applicable organization policies. | The development account owns its own VPC, EC2 instances and databases. |
| Service Control Policy (SCP) | A guardrail that constrains the maximum permissions available to IAM principals in member accounts, including their root users, with AWS-defined exceptions such as service-linked roles. An SCP never grants access; IAM and resource permissions must allow the requested operation. | Prevent unauthorized use of unapproved regions in the Production OU. |
| Shared responsibility | AWS protects the underlying cloud infrastructure; customers remain responsible for their workload configuration, data, identity and other controls. The boundary varies by service. | Patch an EC2 guest OS yourself; AWS operates the S3 infrastructure. |
| IaaS, PaaS, serverless | IaaS gives infrastructure control; PaaS delegates more runtime/platform operation; serverless further abstracts provisioning and capacity management. These models trade operational control against managed convenience. | EC2 versus Elastic Beanstalk versus Lambda. |
| Authentication | Establishes the identity of a user, application or workload. Credentials, federation or tokens can provide proof. | A developer signs in through company SSO. |
| Authorization | Determines what an authenticated principal may do to a resource. AWS evaluates applicable policies, and explicit denies take precedence. | Permit a worker to read one S3 prefix but not delete data. |
| Least privilege | Grant only the actions and resources required by a task. Constrain permissions and review them as the system evolves. | Allow API code to read its own database secret only. |
| Consumption pricing | Charges depend on usage dimensions such as compute time, storage, requests and data transfer. Every architecture has a different cost profile, including possible idle charges. | A Lambda API incurs request/compute costs while an EC2 server incurs instance running costs. |

## Cloud service models

### IaaS — Infrastructure as a Service

AWS provides infrastructure. You manage the operating system, software and applications where applicable. Choose IaaS when you need control over machine configuration, storage or networking, and accept the corresponding operational responsibilities.

| AWS service | Example usage | Azure equivalent |
| --- | --- | --- |
| EC2 | Run an ASP.NET Core API on an Ubuntu VM. You configure and patch the guest OS, install the runtime and deploy the application. | Virtual Machines |
| EBS | Attach a persistent virtual disk to an EC2 instance for application data. You select capacity and performance, manage the filesystem and configure backups. | Managed Disks |
| VPC | Define an isolated virtual network for EC2 instances and other workloads. You configure address ranges, subnets, network access and routing. | Virtual Network |

### PaaS — Platform as a Service

AWS manages the underlying infrastructure and platform. You manage application code, data and configuration. Choose PaaS to reduce infrastructure administration while retaining control over the application and its deployment settings.

| AWS service | Example usage | Azure equivalent |
| --- | --- | --- |
| Elastic Beanstalk | Deploy an ASP.NET Core application to a supported platform. AWS provisions the underlying infrastructure and automates deployments; you configure the environment and platform updates. | App Service (approximate) |
| RDS | Run PostgreSQL for an e-commerce application. AWS manages infrastructure, database engine maintenance and configured backups; you manage schemas, queries, access and database configuration. | Azure Database for PostgreSQL |
| Amplify Hosting | Deploy a React frontend from a Git repository. AWS manages hosting, build/deployment integration and content delivery; you manage the frontend and build configuration. | Static Web Apps |

RDS is an example of a managed database platform, also known as Database as a Service (DBaaS).

### Serverless

AWS manages server provisioning and underlying compute infrastructure. You focus on application logic and workload configuration. There are still servers, but you do not provision or maintain them directly; scaling and billing depend on the service and its configuration.

| AWS service | Example usage | Azure equivalent |
| --- | --- | --- |
| Lambda | Process an order when an API request or queue message arrives. AWS manages execution environments and capacity; you supply code, dependencies, permissions and resource settings. | Azure Functions |
| Fargate | Run a containerized .NET API or Python worker using ECS or supported EKS workloads without managing worker VMs. You configure the container image, CPU, memory, networking and application scaling. | Container Apps / Container Instances (approximate) |
| DynamoDB | Store orders or shopping carts using key-based access without provisioning database servers. You design keys, indexes, access controls and the capacity mode. | Cosmos DB (approximate) |

**Key distinction:** IaaS and PaaS describe service responsibility boundaries. Serverless describes an operational model that abstracts server management and can overlap with PaaS. Serverless does not necessarily mean scale-to-zero or no idle cost; for example, running Fargate tasks consume billable resources even without requests.

## AWS services

Azure equivalents in this guide are approximate, not feature-for-feature matches.

| Service | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) | Defines identities, roles and policies for AWS API access. Applications should normally use roles with temporary credentials instead of long-lived keys. | Entra ID and Azure RBAC |
| [STS](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) | Issues temporary AWS credentials, including when a trusted principal assumes an IAM role. Useful for cross-account access and federation. | Entra token issuance / managed identity mechanisms |
| [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html) | Provides centralized workforce access to AWS accounts through identity sources and permission sets. Useful for employee access across environments. | Entra ID enterprise access |
| [Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) | Central service for managing a multi-account estate. Organize accounts into OUs, apply inherited policy guardrails, consolidate billing and delegate supported administration to member accounts. | Azure management groups (approximate) |
| [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) | Tracks cost or usage against configured thresholds and sends alerts. Budget alerts alone do not automatically cap spending. | Azure budgets |
| [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) | Analyzes historical and forecasted AWS cost and usage by dimensions such as service, account and tags. Use it to identify cost drivers and trends. | Azure Cost Management |

## Comparisons

| Choice | Decision criteria |
| --- | --- |
| Single account vs multiple accounts | A sandbox can use one account; production systems benefit from separate ownership, permissions, quotas and financial boundaries. |
| IAM user vs role | Prefer federated workforce access and roles for workloads. Long-lived IAM user credentials are exceptional, not the normal application authentication mechanism. |
| On-demand vs Savings Plans / Reserved Instances vs Spot | On-demand avoids commitments; commitments suit predictable eligible usage; Spot uses interruptible spare capacity and suits fault-tolerant jobs. Compare coverage, term, utilization and interruption risk. |
| Multi-AZ vs multi-region | Multi-AZ addresses local infrastructure outages. Multi-region may address regional disruptions or geographic requirements, but adds replication, routing, failover and cost complexity. |

## Practical example — organization structure

```mermaid
flowchart TD
    ORG[Example company organization] --> ROOT[Organization root]
    ROOT --> MGMT[Management account - administration and billing]
    ROOT --> SECURITY[Security OU]
    ROOT --> NONPROD[Non-production OU]
    ROOT --> PROD[Production OU]
    SECURITY --> AUDIT[Audit account]
    NONPROD --> DEV[Development account]
    NONPROD --> STAGE[Staging account]
    PROD --> ORD[Orders account]
    PROD --> PAY[Payments account]
```

The company operates one organization with independent AWS accounts. Organization-wide guardrails can attach at the root; production-specific guardrails attach to the Production OU and affect its member accounts. An IAM Identity Center permission set provides authorized workforce access to selected accounts, rather than automatically granting access everywhere.

An organization groups accounts, not Regions or Availability Zones. For example, the Orders account can own VPCs and EC2 instances in Frankfurt and Ireland, subject to its applicable policies and regional service availability.

## Practical example — development and production isolation

```mermaid
flowchart TD
    DEV[Developer] --> SSO[IAM Identity Center]
    ORG[AWS Organizations] --> D[Development account]
    ORG --> P[Production account]
    SSO --> DR[Developer role]
    SSO --> PR[Restricted production role]
    DR --> D
    PR --> P
    D --> B[Budget and cost tracking]
    P --> B
```

A team deploys an e-commerce application into development and production accounts. Developers work with a development role; CI/CD assumes a dedicated deployment role in production. A production workload uses its own role, not the developer's credentials.

**Exercise:** In a sandbox, configure a budget notification, inspect account and region settings, and use an authorized role to list permitted S3 resources. Check that unrelated actions are denied; delete any temporary resources afterward.

## Knowledge checklist

- [ ] Explain regions, AZs and edge locations.
- [ ] Explain organization root, OUs, management and member accounts, and how SCPs inherit.
- [ ] Explain account boundaries, roles, temporary credentials and SCPs.
- [ ] Distinguish shared responsibility for EC2 and managed services.
- [ ] Explain IaaS, PaaS and serverless, with three AWS examples each.
- [ ] Understand the cost impact of idle capacity, requests and transfer.
- [ ] Explain why budget alerts are not hard spending limits.

## References

- [AWS global infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html)
- [AWS Availability Zones and fault isolation boundaries](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html)
- [Shared responsibility](https://docs.aws.amazon.com/wellarchitected/latest/framework/shared-responsibility.html)
- [AWS Organizations terminology and concepts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html)
- [AWS pricing](https://aws.amazon.com/pricing/)
- [AWS cloud computing models](https://aws.amazon.com/types-of-cloud-computing/)
- [Choosing an AWS compute service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-compute-service.html)
