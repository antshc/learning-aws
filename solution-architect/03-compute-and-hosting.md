# 3. Compute and hosting

**Goal:** Select an execution and hosting model based on workload lifetime, scaling behavior, required control and operational cost.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| Virtual machine (VM) | A virtualized computer with its own guest operating system. You manage software and patching, gaining control over runtime and system configuration. | An appliance with Docker, custom networking and kernel settings on EC2. |
| Container | Packages an application and dependencies into an isolated process environment sharing a host kernel. Images improve reproducibility and portability; running containers still require compute and lifecycle management. | A .NET API image running as an ECS task. |
| Orchestration | Schedules workloads, manages desired replicas, health and deployments across compute capacity. It separates application deployment from individual machine placement. | ECS replaces a failed task automatically. |
| Serverless functions | Execute code on demand in managed execution environments. The provider handles host provisioning and much of scaling; function duration, startup and integration constraints still matter. | Lambda processes an uploaded image. |
| Horizontal vs vertical scaling | Horizontal scaling adds instances or tasks; vertical scaling increases capacity per unit. Stateless designs simplify safe horizontal scaling. | Increase API replicas instead of enlarging one VM. |
| Elasticity | Automatically adjusts capacity as demand changes. It differs from scalability, which is the ability to handle growth at all. | Scale workers in response to SQS backlog. |
| Stateless application | Keeps durable business state outside the compute instance. A replacement instance can process any request using shared data stores or client state. | API sessions use tokens and persisted order state lives in RDS. |
| Cold start | Startup overhead when a new execution environment initializes. The impact depends on workload runtime, dependencies and concurrency strategy. | A function taking longer on its first invocation after scaling. |
| Deployment strategy | Controls how new application versions replace old versions, balancing release speed and rollback risk. | Rolling, blue/green or canary deployment. |

## AWS services

| Service | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) | Provides virtual machine capacity with configurable OS, instance type, disks and networking. Use it when the workload needs infrastructure control, long-running processes or specialized software. | Virtual Machines |
| [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) | Maintains desired EC2 capacity, replaces unhealthy instances and scales according to policies. Pair with a load balancer for resilient stateless services. | VM Scale Sets |
| [ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) | AWS-native container orchestrator. Task definitions describe containers and resources, tasks are running units, and services maintain desired replicas. | Container Apps (approximate) |
| [Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) | Managed container compute for ECS and supported EKS workloads; no customer-managed worker VMs are needed. Pay for allocated resources and task execution time under its pricing model. | Container Instances / Container Apps |
| [EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) | Managed Kubernetes service offering the Kubernetes API and ecosystem. Choose it when Kubernetes tooling, operators or organizational standards justify cluster complexity; management responsibility depends on capacity mode. | AKS |
| [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) | Executes functions triggered by events or API calls in managed environments. Suits bounded request handling and event processing; assess invocation duration, concurrency, startup and payload constraints. | Azure Functions |
| [ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) | Managed container image registry including permissions and image lifecycle management. CI pushes images; deployment platforms pull them using authorized roles. | Container Registry |
| [Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) | Managed web hosting and build/deploy workflow for supported frontend frameworks. Use it to publish React applications without assembling storage, CDN and build automation yourself. | Static Web Apps |
| [Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) | Managed application deployment platform that provisions underlying AWS resources such as EC2 and load balancers according to environment configuration. Useful for conventional web applications that need a managed deployment workflow but still expose infrastructure choices. | App Service (approximate) |

## Comparisons

| Choice | Decision criteria |
| --- | --- |
| EC2 vs ECS on Fargate | EC2 for host control or legacy appliances; containers on Fargate for packaged applications without managing worker nodes. |
| ECS vs EKS | ECS for AWS-native orchestration with fewer Kubernetes-specific operational concerns; EKS when Kubernetes APIs, ecosystem or skills are a requirement. Both support different capacity options. |
| Lambda vs container service | Lambda for bounded, demand-driven invocations; container service for long-running processes, persistent connections or more runtime control. Evaluate concurrency, workload duration and idle/peak costs. |
| Amplify Hosting vs S3 + CloudFront | Amplify for integrated frontend delivery workflow; S3 + CloudFront for static assets with independently controlled infrastructure, deployment and CDN settings. |
| Elastic Beanstalk vs ECS | Beanstalk for conventional app environments and supported platform stacks; ECS for container-centric services with explicit task configuration and networking. |

## Practical example — choose a web API hosting model

```mermaid
flowchart TD
    UI[React on Amplify Hosting]
    UI --> G[API Gateway]
    UI --> A[ALB]
    subgraph Option A - demand-driven API
        G --> FN[Lambda]
        FN --> D1[DynamoDB]
    end
    subgraph Option B - container API
        A --> ECS[ECS / Fargate]
        ECS --> D2[RDS]
    end
    CI[CI pipeline] --> ECR[ECR]
    ECR -. image .-> ECS
```

A new order API has bursty traffic and a short execution path. Lambda is a reasonable starting point when its limits and integration model fit. A long-running .NET processing service with steady load and custom runtime requirements may fit ECS better. The database shown is an independent choice: both compute options can access relational or NoSQL data with appropriate configuration.

**Exercise:** Sketch deployment and rollback for both options. Estimate costs at low and peak demand; test autoscaling, latency, managed service limits and operational effort before choosing.

For additional study material:

- [AWS Fargate vs ECS vs Elastic Beanstalk vs Lambda — exam comparison](03-compute-services-comparison.md)
- [AWS compute hosting — Solution Architect business cases](03-compute-business-cases.md)
- [AWS Amplify Gen 3 — full-stack application management](03-amplify-gen3.md)

## Knowledge checklist

- [ ] Distinguish ECS, Fargate, EKS and ECR.
- [ ] Explain VM, container and function responsibilities.
- [ ] Choose an execution model for an API and background worker.
- [ ] Explain horizontal scaling, deployment and cold starts.
- [ ] Compare frontend hosting options.

## References

- [Choosing an AWS compute service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-compute-service.html)
- [AgentCore runtime deployment options](https://github.com/antshc/agent-core/blob/main/docs/research/agentcore-runtime-deployment-options.md) (AI architecture extension)
