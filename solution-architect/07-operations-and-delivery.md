# 7. Operations and delivery

**Goal:** Deliver infrastructure and applications reproducibly, observe their behavior and recover from failures with measurable objectives.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| Infrastructure as Code (IaC) | Declares infrastructure configuration as version-controlled code instead of manual console changes. Changes can be reviewed and reproduced; templates, plans and state may contain sensitive information. | Terraform defines VPC, ECS, RDS and IAM. |
| Desired state and drift | Desired state describes intended infrastructure; drift occurs when real resources differ from that definition. Detection allows deliberate reconciliation instead of silently overwriting changes. | A manually modified security group differs from the declared code. |
| CI (Continuous Integration) | Automatically builds and validates code changes. Feedback from linting, tests and security checks reduces integration risk. | A PR runs unit, integration and Terraform validation tests. |
| CD (Continuous Delivery / Deployment) | Automates artifact promotion and deployment. Continuous delivery keeps changes deployable with possible approval; continuous deployment automatically releases qualifying changes. | Promote the same container image digest from staging to production. |
| Immutable artifact | A versioned build artifact that is not altered during promotion. Configuration and environment-specific secrets are supplied separately. | Deploy a tested ECR image by digest. |
| Rolling deployment | Gradually replaces old instances with new ones while maintaining available capacity. Versions may coexist, so compatibility matters. | ECS replaces tasks in batches. |
| Blue/green deployment | Runs old and new environments side by side, then shifts traffic. Rollback may be fast, but shared data/schema changes and side effects still constrain it. | Switch ALB target groups after verifying the new release. |
| Canary deployment | Sends a limited portion of traffic to a new version while monitoring health. Increase exposure if metrics meet criteria; roll back when a release regresses. | Release to a small traffic percentage before full rollout. |
| Observability | Ability to infer internal behavior from system outputs such as logs, metrics and traces. Instrument business and technical signals, correlate requests and protect sensitive data. | Trace an order from API request through worker processing. |
| Log, metric, trace | Logs record events, metrics are numerical measurements over time, and traces follow operations across components. Each answers different troubleshooting questions. | Error logs, p95 latency and a distributed request trace. |
| SLI, SLO and SLA | An SLI measures service behavior; an SLO is the target for an SLI; an SLA is a service agreement that can include remedies. Choose measurements from customer expectations. | 99.9% of valid order requests succeed in a defined monthly window (illustrative SLO). |
| RTO and RPO | Recovery Time Objective is the maximum target recovery duration after disruption; Recovery Point Objective is the maximum target data loss measured in time. Validate both through recovery tests. | Restore service within 30 minutes and lose no more than 5 minutes of data. |
| MTTR | Mean time to repair or restore, depending on the defined measurement. Track start/end criteria consistently; it is an observed operational metric, not a recovery commitment. | Measure incident start until customer-facing recovery. |
| Disaster recovery (DR) | Restores service after serious disruption through data recovery, infrastructure, dependencies and procedures. Availability mechanisms alone do not ensure DR. | Rebuild a workload from IaC, restore its backup, and switch DNS. |

## AWS services and tools

| Service / tool | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) | AWS-native IaC engine that provisions resources in stacks from templates. Change sets help preview stack changes; review replacements, dependencies and deletion protection. | ARM templates / Bicep |
| [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html) | Code-oriented IaC framework using supported languages and reusable constructs. It synthesizes CloudFormation templates rather than replacing the deployment engine. | Bicep / Pulumi (approximate) |
| [Terraform](https://developer.hashicorp.com/terraform/docs) | Provider-based IaC tool for AWS and other platforms. Uses state to map declared resources to actual infrastructure; protect state and review plans before applying. | Terraform with Azure providers |
| [CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) | Managed build execution for compiling, testing and packaging. Define build commands and narrowly scoped execution permissions. | Azure Pipelines build agents |
| [CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) | Managed release workflow coordinating source, builds, tests, approvals and deployment actions. Use it when an AWS-native pipeline fits the team's toolchain. | Azure Pipelines |
| [CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html) | Automates supported deployments and traffic shifting for EC2/on-premises, Lambda and ECS deployment configurations. Capabilities vary by target platform. | Azure Pipelines deployments (approximate) |
| [CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) | Collects workload metrics, logs, alarms and dashboards through supported integrations and instrumentation. Configure actionable thresholds and retention; not every signal is collected automatically. | Azure Monitor / Log Analytics |
| [X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) | Distributed tracing service that helps identify latency and dependency failures. Instrument new applications with supported OpenTelemetry approaches and check current SDK guidance. | Application Insights |
| [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html) | Central policy-driven backup for supported resource types, with retention and restore workflows. Backup support and restore capabilities vary by resource and region; test recoverability. | Azure Backup |
| [Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) | Operational management for supported nodes and environments, including automation, patching and session access. Use controlled permissions rather than opening administrative network ports unnecessarily. | Azure Automation / Arc (approximate) |

## Comparisons

| Choice | Decision criteria |
| --- | --- |
| CloudFormation vs CDK vs Terraform | CloudFormation for AWS-native templates; CDK for typed/reusable code synthesizing templates; Terraform for provider-based IaC and shared multi-platform practices. |
| CodePipeline vs GitHub Actions | CodePipeline integrates AWS release services; GitHub Actions integrates repository-based workflows and can federate to AWS with OIDC. Choose based on team ownership, governance and existing tooling. |
| Logs vs metrics vs traces | Metrics answer what is degrading and by how much; logs show discrete details; traces identify the operation/dependency responsible. |
| Rolling vs blue/green vs canary | Rolling is incremental replacement; blue/green isolates deployments before switching; canary measures behavior using limited exposure. Always consider schema and message compatibility. |
| Backup/restore vs pilot light vs warm standby vs active-active | Progressively maintain more runtime capacity and complexity in a recovery environment. Choose from actual RTO/RPO, dependency behavior and tested recovery—not labels alone. |

## Practical example — automated service deployment

```mermaid
flowchart LR
    G[Git change] --> CI[CI tests and scanning]
    CI --> IMG[ECR immutable image]
    CI --> PLAN[IaC plan / review]
    PLAN --> APP[Apply approved infrastructure]
    IMG --> ST[ECS staging]
    APP --> ST
    ST --> TEST[Smoke tests / approval]
    TEST --> PROD[ECS production rollout]
    PROD --> CW[CloudWatch alarms and traces]
    PROD --> DB[(RDS)]
    DB --> BACK[AWS Backup / restore test]
    CW -. regression .-> R[Rollback decision]
```

A GitHub Actions or AWS-native pipeline builds the image once, runs tests, and applies reviewed infrastructure changes. Workloads receive secrets at runtime using authorized identities. Production rollout uses health checks, error-rate/latency alarms and a documented rollback approach. Recovery is validated independently by restoring data and deploying into a recovery environment.

**Exercise:** Define measurable release gates and an RTO/RPO, then test a failed deployment and a database restore. Record measured recovery duration, latest recovered data and any dependency failures.

## Knowledge checklist

- [ ] Explain IaC, drift, state, plans and immutable artifacts.
- [ ] Distinguish CI from delivery/deployment.
- [ ] Choose deployment and rollback strategies.
- [ ] Explain logs, metrics, traces and SLI/SLO/SLA.
- [ ] Distinguish RTO, RPO and actual recovery measurements.

## References

- [Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Operational excellence pillar](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)
