# 6. Security

**Goal:** Design identity boundaries, data protection, network exposure and security monitoring without relying on blanket access.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| Identity federation | Uses an external identity provider to establish identity and obtain access through trusted assertions or tokens. This avoids separate permanent credentials for each application or AWS account. | Employees sign in through an enterprise identity provider to IAM Identity Center. |
| Principal | A user, role session or other entity that issues an AWS request. Policies and trust relationships determine the actions a principal can take. | An ECS task role session reads an S3 object. |
| IAM role and trust policy | A role is an identity with permissions that can be assumed by trusted principals. The trust policy governs who may assume it; permissions policies govern subsequent actions. | Lambda assumes its execution role to write logs. |
| Identity-based policy | Attaches allowed/denied actions and resources to an IAM identity. It answers what that identity may request, subject to all applicable policy evaluation. | Allow an application role to read a specific S3 bucket prefix. |
| Resource-based policy | Attaches permissions to a resource and identifies eligible principals. Some services use these policies for cross-account access; requirements vary by service. | A bucket policy permits a role from another account to access a prefix. |
| Permission boundary / SCP | A permissions boundary limits the identity-based permissions an IAM identity can receive; an SCP limits eligible permissions in affected member accounts. Neither grants permission, and evaluation varies with resource policies and principals. | Prevent unauthorized assignment of broad administrative roles. |
| PassRole | IAM permission to pass an eligible role to an AWS service when creating or configuring a resource; it is not the same as assuming the role. Scope it to the intended role and service. | Deployment pipeline passes a restricted task role to ECS. |
| Secret | Sensitive credential such as a password or API key. Store it separately from application code, restrict access and plan rotation. | A database password in Secrets Manager. |
| Encryption at rest | Protects stored bytes using cryptographic keys. Key access and data access are distinct controls. | S3 objects encrypted using a KMS key. |
| Encryption in transit | Protects communication against interception or tampering using protocols such as TLS. Validate certificates and define trust across each relevant network connection. | HTTPS between browser and load balancer. |
| Defense in depth | Combines identity, network, application, data and monitoring controls so one failure does not invalidate all protection. | A private database also requires authentication and narrowly scoped access. |
| Detection vs prevention | Prevention limits unwanted activity; detection identifies suspicious behavior or configuration. Detection requires a response process and is not automatic prevention. | WAF filters web requests while GuardDuty produces findings. |
| Audit trail | Records evidence of activities such as API calls and administrative changes. Configure event coverage, retention and access according to investigation or compliance needs. | Identify the role that modified a security group. |

## AWS services

| Service | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) | Manages AWS principal permissions through policies and roles. Use distinct workload roles and avoid shared credentials; IAM is not a customer identity directory. | Entra ID and Azure RBAC |
| [Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) | Supports application-user authentication using user pools and federation, and temporary AWS credentials through identity pools when required. Use appropriate OAuth/OIDC flows and verify tokens at protected APIs. | Entra External ID |
| [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) | Manages cryptographic keys and authorized cryptographic operations. AWS services commonly use envelope encryption so data is encrypted with data keys whose protection is controlled by KMS. | Key Vault keys |
| [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) | Stores and retrieves secrets with IAM access, encryption and supported rotation workflows. Rotation must remain coordinated with the actual downstream credentials. | Key Vault secrets |
| [WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) | Web application firewall for supported HTTP-facing AWS services. Rules help filter requests by properties, known attack patterns or rate; WAF does not replace authorization or validation. | Azure WAF |
| [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) | Records supported AWS activity events for auditing. Configure trails or other supported storage/query options and data-event coverage based on which activities must be audited. | Azure Activity Log (approximate) |
| [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) | Managed threat detection that analyzes supported signals and emits findings. Route findings to investigation or automated response procedures; it does not automatically block every threat it detects. | Defender for Cloud / Sentinel (approximate) |
| [ACM](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) | Provisions and manages supported TLS certificates for integrated services. Attach certificates to endpoints such as ALB or CloudFront and plan validation and renewal. | Managed TLS certificates / Key Vault certificates |
| [Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) | Stores configuration parameters and optionally encrypted values. Use it for hierarchical configuration; choose Secrets Manager when dedicated secret rotation and lifecycle capabilities are needed. | App Configuration / Key Vault (approximate) |

## Comparisons

| Choice | Decision criteria |
| --- | --- |
| IAM vs Cognito | IAM governs AWS resource access by workforce or workloads; Cognito addresses application-user identity and optionally federated AWS credentials. |
| Role assumption vs PassRole | AssumeRole obtains temporary credentials for a trusted role; PassRole authorizes assigning a role to an AWS service that will use it. |
| Identity policy vs resource policy | Identity policies govern the identity's request permissions; resource policies govern eligible principals at the resource. Check both for cross-account scenarios. |
| KMS vs Secrets Manager | KMS controls cryptographic key usage; Secrets Manager protects and manages secret values. They are complementary. |
| Security group vs WAF | Security groups filter network traffic around interfaces; WAF evaluates supported application-layer HTTP traffic. Neither replaces business authorization. |
| CloudTrail vs GuardDuty vs CloudWatch | CloudTrail records activity; GuardDuty detects suspicious patterns; CloudWatch monitors workload behavior. Combine evidence and alerts. |

## Practical example — authenticated order API

```mermaid
flowchart TD
    U[Customer] --> C[Cognito user pool]
    C -. token .-> U
    U --> WAF[WAF-protected ALB / supported API Gateway]
    WAF --> API[API workload]
    C -. token validation configuration .-> API
    API --> AUTH[Business authorization]
    AUTH --> DB[Private database]
    API --> SM[Secrets Manager]
    R[IAM workload role] -. scoped AWS permissions .-> API
    SM --> KMS[KMS]
    API --> S3[S3 with KMS encryption]
    CT[CloudTrail] --> AUDIT[Audit review]
    GD[GuardDuty] --> ALERT[Security response]
```

The customer uses a Cognito token to access the API. The application validates identity and enforces ownership of each order, not just possession of a valid token. An independent IAM role reads the database secret and accesses only required objects. Encryption, private network placement, logging and threat findings provide extra control.

**Exercise:** Draw identities and trust boundaries. Test expired tokens, access to another customer's order, and attempts by the workload role to access unrelated secret paths. Review audit coverage and secret rotation behavior.

## Knowledge checklist

- [ ] Distinguish authentication, authorization, roles and trust.
- [ ] Explain temporary credentials, PassRole, boundaries and SCPs.
- [ ] Distinguish application authorization from AWS IAM permissions.
- [ ] Explain secrets, key management and encryption.
- [ ] Select preventive, detective and audit controls.

## References

- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Security pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
