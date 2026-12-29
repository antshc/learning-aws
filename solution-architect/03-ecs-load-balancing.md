# Amazon ECS — Load balancing with ALB

Companion to [Compute and hosting](03-compute-and-hosting.md) and [Networking](02-networking.md).

ECS manages task placement, lifecycle and desired replica count. An Application Load Balancer (ALB) distributes HTTP/HTTPS requests across those tasks. The ALB is a separate AWS resource that must be provisioned and associated with the ECS Service.

## Architecture

```mermaid
flowchart TD
    C[Client] --> A[ALB - HTTPS listener 443]
    A --> TG[Target Group - HTTP 8080]
    subgraph ECS[ECS Service on Fargate]
        T1[Task 1 - API container]
        T2[Task 2 - API container]
        T3[Task 3 - API container]
    end
    TG --> T1
    TG --> T2
    TG --> T3
    S[ECS service scheduler] -. registers and deregisters targets .-> TG
```

## Configuration

| Resource | Configuration |
| --- | --- |
| ALB | VPC, subnets in at least two Availability Zones, security group |
| Listener | HTTPS, ACM certificate, routing rules |
| Target Group | Target type `ip` for Fargate or other `awsvpc` tasks, port, health check path (e.g. `/health`) |
| ECS Service | Target group ARN, container name, container port, desired task count |
| ECS Service Auto Scaling | Minimum/maximum task counts and scaling policies, when automatic scaling is needed |

Provision these resources together using Terraform, CloudFormation or AWS CDK. The ECS console can also help create the load-balancing configuration.

For a public API, use an internet-facing ALB in public subnets and ECS tasks in private subnets across AZs. Allow application port traffic from the ALB security group to the task security group; tasks do not need public IPs to receive ALB traffic.

## Runtime behavior

1. ECS starts the desired number of tasks and registers their endpoints with the target group using its service-linked role.
2. ALB performs health checks and normally routes requests to healthy targets.
3. ECS replaces service tasks that fail load balancer health checks, subject to the configured health check grace period.
4. Scaling or deployments cause ECS to register new targets and deregister removed targets. Connection draining lets in-flight requests finish within the configured timeout.

With Fargate, example targets are `10.0.1.15:8080`, `10.0.2.21:8080` and `10.0.1.32:8080`. ECS maintains these registrations; application code does not need to discover or register replicas.

## ALB routing algorithms

| Algorithm | Behavior |
| --- | --- |
| Round robin (default) | Distributes requests sequentially among healthy targets. |
| Least outstanding requests | Selects targets with the fewest requests in progress. Useful for variable request processing times. |
| Weighted random | Randomized distribution with optional automatic anomaly mitigation. |

The algorithm is configured on the target group, not on ECS. Task autoscaling and load balancing are independent: scaling adjusts capacity, while the ALB distributes traffic.

## Sharing an ALB

One ALB can route multiple ECS services using host- or path-based rules. Use a separate target group for each service.

```mermaid
flowchart LR
    C[Client] --> A[Shared ALB]
    A -->|/orders/*| O[Orders target group]
    A -->|/products/*| P[Products target group]
    O --> S1[ECS Orders API]
    P --> S2[ECS Products API]
```

Use ALB for HTTP/HTTPS APIs and NLB for TCP, UDP or TLS workloads that need transport-layer balancing. An ECS background worker consuming SQS messages generally does not require a load balancer.

## References

- [Use an Application Load Balancer for Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html)
- [ECS service definition parameters](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service_definition_parameters.html)
- [ALB target group attributes and routing algorithms](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
