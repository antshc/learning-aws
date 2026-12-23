# AWS learning roadmap — Solution Architect

Audience: experienced software engineers moving toward AWS solution architecture.
Goal: design secure, resilient and cost-effective systems; use the Solutions Architect – Associate certification as a baseline rather than the sole outcome.

## Learning roadmap

Suggested duration: 8 weeks, 5–8 hours per week. Accelerate familiar topics based on a diagnostic assessment.

| Stage | Topics | AWS services | Practical exercise |
| --- | --- | --- | --- |
| 1. Cloud foundations | Regions, AZs, shared responsibility, accounts, authorization, pricing | IAM, STS, Organizations, Budgets, Cost Explorer | Create a sandbox, configure a budget alert and assume a least-privilege role |
| 2. Networking | CIDR, subnets, routing, DNS, private connectivity, load balancing | VPC, security groups, NACLs, NAT Gateway, VPC endpoints, Route 53, ALB/NLB, CloudFront | Design a two-AZ VPC with public ingress and private workloads |
| 3. Compute and hosting | VMs, containers, functions, scaling, deployment trade-offs | EC2, Auto Scaling, ECS, Fargate, EKS, Lambda, ECR, Amplify, Elastic Beanstalk | Compare hosting a React frontend and API on Lambda versus ECS |
| 4. Data and storage | Object/block/file storage, relational vs NoSQL, caching, backups | S3, EBS, EFS, RDS, Aurora, DynamoDB, ElastiCache | Design a data model, backup and recovery approach for an order service |
| 5. Integration | Synchronous APIs, queues, pub/sub, event routing, workflows | API Gateway, SQS, SNS, EventBridge, Step Functions | Build an asynchronous order-processing pipeline with retries and a DLQ |
| 6. Security | Identity federation, secrets, encryption, internet-facing protection, audit | IAM, Cognito, KMS, Secrets Manager, WAF, CloudTrail, GuardDuty | Add authenticated access and scoped service-to-service permissions |
| 7. Operations and delivery | IaC, CI/CD, logging, metrics, tracing, disaster recovery | Terraform or CloudFormation/CDK, CloudWatch, X-Ray, CodeBuild, CodePipeline, AWS Backup | Deploy the application reproducibly and test recovery against an RTO/RPO |
| 8. Architecture review | Availability, performance, cost, sustainability, operational trade-offs | Well-Architected Tool, Pricing Calculator | Review the capstone, estimate cost and defend architectural decisions |

## Architecture decision checklist

- [ ] EC2 vs ECS/Fargate vs EKS vs Lambda: execution model, control, scaling and operational overhead.
- [ ] API Gateway vs ALB: API management, request routing, integrations and workload characteristics.
- [ ] Amplify Hosting vs S3 + CloudFront: managed frontend workflow versus configurable static hosting.
- [ ] RDS/Aurora vs DynamoDB: transactions, access patterns, consistency, scaling and cost.
- [ ] SQS vs SNS vs EventBridge: work queues, fan-out and event routing.
- [ ] Multi-AZ vs multi-region: availability, disaster recovery, dependencies and cost.
- [ ] IAM roles vs user identities; resource-based vs identity-based policies.
- [ ] Public vs private subnets, NAT vs VPC endpoints.
- [ ] On-demand vs commitments vs Spot capacity: workload and interruption tolerance.

For each choice, explain the business requirement, alternatives, operational consequences and approximate cost drivers.

## Reference architectures

### Serverless web application

```mermaid
flowchart LR
    UI[React / Amplify Hosting] --> API[API Gateway]
    ID[Cognito] -. authorization .-> API
    API --> FN[Lambda]
    FN --> DB[DynamoDB]
    FN --> S3[S3]
    FN --> Q[SQS]
    Q --> W[Lambda worker]
```

Suitable for variable traffic and event-driven workloads with limited infrastructure management.

### Container-based web application

```mermaid
flowchart LR
    UI[Browser] --> CDN[CloudFront / S3]
    UI --> ALB[Application Load Balancer]
    ALB --> ECS[ECS / Fargate]
    ECS --> DB[RDS / Aurora]
    ECS --> CACHE[ElastiCache]
    ECS --> CW[CloudWatch]
```

Suitable for long-running services, containerized APIs and workloads needing more control over the execution environment.

## Well-Architected review

Apply all six [AWS Well-Architected pillars](https://docs.aws.amazon.com/wellarchitected/latest/userguide/waf.html):

| Pillar | Architecture review questions |
| --- | --- |
| Operational excellence | Can the team deploy, observe and troubleshoot changes safely? |
| Security | Are privileges scoped, data protected and access auditable? |
| Reliability | Which failures can the system tolerate? Are recovery objectives tested? |
| Performance efficiency | Is the compute and data architecture appropriate for the measured workload? |
| Cost optimization | What drives the bill at idle and under peak demand? |
| Sustainability | Does resource allocation track demand, and can unnecessary processing be reduced? |

## Certification and resources

- [AWS Certified Solutions Architect – Associate exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html): baseline of architecture knowledge.
- [AWS Certified Solutions Architect – Professional](https://aws.amazon.com/certification/certified-solutions-architect-professional/): advanced, complex and multi-account architecture.
- [AWS Skill Builder](https://skillbuilder.aws/): follow the official exam preparation plan and labs.
- [AWS Architecture Center](https://aws.amazon.com/architecture/): reference architectures and design guidance.
- [AWS Workshops](https://workshops.aws/): hands-on exercises.
- [AWS Pricing Calculator](https://calculator.aws/): estimate architecture costs.

Use official practice assessments, revisit weak areas and review the current exam guide before booking. Remove lab resources when finished; budget alerts are not hard spending limits.

## AI architecture extension

After the general cloud foundations, study model inference, managed retrieval, agent deployment, identity, evaluation and observability:

- [AI Practitioner learning roadmap](aws-certified-ai-practitioner.md)
- [AWS agent architecture resources](https://github.com/antshc/agent-core/blob/main/docs/research/aws-agent-architecture-resources.md)
- [RAG with AWS Bedrock](https://github.com/antshc/agent-core/blob/main/docs/research/rag-aws-bedrock.md)
- [AgentCore runtime deployment options](https://github.com/antshc/agent-core/blob/main/docs/research/agentcore-runtime-deployment-options.md)
- [AgentCore multi-agent architecture](https://github.com/antshc/agent-core/blob/main/docs/research/agentcore-multi-agent-architecture.md)
