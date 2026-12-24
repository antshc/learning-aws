# AWS Fargate vs ECS vs Elastic Beanstalk vs Lambda

Exam-oriented comparison for [Chapter 3 — Compute and hosting](03-compute-and-hosting.md).

## Amazon ECS — Elastic Container Service

- Container orchestration: schedules, deploys, scales and monitors container tasks.
- Supports EC2 and Fargate compute capacity, among other supported capacity options.
- Supports long-running applications, microservices and batch workloads.
- Uses AWS-native task definitions, services and clusters rather than requiring Kubernetes.
- **Exam keyword:** Container orchestration.

## AWS Fargate

- Serverless compute engine for containers, used with ECS and supported EKS workloads.
- No customer-managed EC2 worker instances.
- Configure container CPU, memory, networking and task or service scaling.
- Supports long-running containers without the standard Lambda 15-minute invocation limit.
- Pay for allocated compute resources while tasks run, including idle running tasks.
- **Exam keyword:** Containers without managing servers.

## AWS Elastic Beanstalk

- Managed application deployment platform (PaaS).
- Provisions EC2 instances, Auto Scaling Groups and, for load-balanced environments, load balancers.
- Supports traditional web applications and supported Docker platforms.
- You configure instance types, environment settings and scaling policies.
- Retains access to underlying EC2 instances; manage persistent configuration through Beanstalk because instances can be replaced.
- Pay for the underlying resources; Beanstalk itself has no additional service charge.
- **Exam keyword:** Deploy web applications with minimal infrastructure administration.

## AWS Lambda

- Serverless function execution.
- Event-driven: HTTP requests through supported integrations, SQS messages, S3 events and scheduled invocations.
- Automatically provisions and scales managed execution environments within applicable quotas.
- Standard functions have a maximum execution time of 15 minutes per invocation.
- Pricing typically depends on requests and execution duration; optional capacity features can introduce additional costs.
- **Exam keyword:** Short-lived, event-driven processing without managing servers.

## Key architecture difference

```mermaid
flowchart TD
    ECS[Amazon ECS — Orchestration] --> EC2[EC2 — VM capacity]
    ECS --> F[Fargate — Serverless container capacity]
    B[Elastic Beanstalk — PaaS] --> EC2
    L[Lambda — Serverless functions] --> M[AWS-managed execution environment]
```

ECS is the orchestrator; EC2 and Fargate are alternative execution capacity options for ECS. Elastic Beanstalk and Lambda offer different application deployment and execution models.

## Exam decision guide

| Exam requirement | Service |
| --- | --- |
| Orchestrate Docker containers natively on AWS | ECS |
| Run containers without managing servers | ECS + Fargate |
| Run containers with control over host infrastructure | ECS + EC2 |
| Deploy a traditional web application with minimal infrastructure administration | Elastic Beanstalk |
| Process events with short-lived execution | Lambda |
| Run long-running serverless containers | ECS + Fargate |

**Remember:** ECS and Fargate are complementary services, not competing alternatives. A workload can also combine several compute models based on its requirements.

See [Compute hosting — business cases](03-compute-business-cases.md) for practical architecture decisions and rationale.

## References

- [Choosing an AWS compute service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-compute-service.html)
- [AWS Fargate or AWS Lambda?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/fargate-or-lambda.html)
- [Elastic Beanstalk EC2 instances](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.ec2.html)
- [Elastic Beanstalk pricing](https://aws.amazon.com/elasticbeanstalk/pricing/)
