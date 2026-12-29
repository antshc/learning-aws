# Amazon RDS — Password and key rotation

## Rotation mechanisms

| Credential | AWS service | Rotation |
| --- | --- | --- |
| Master database password | RDS + Secrets Manager | Every 7 days by default |
| Application database password | Secrets Manager + Lambda | Configurable schedule |
| IAM database authentication token | IAM | Expires after 15 minutes |
| Encryption key material | KMS | Annual by default when enabled |
| TLS server certificate | RDS | Automatic with supported CA; restart may be required |

## Database password rotation

**Master user:** RDS generates the password, stores it in Secrets Manager and rotates it internally. No customer-deployed rotation Lambda is necessary.

**Application user:** Secrets Manager invokes a rotation Lambda that changes the password in the database, tests the new credentials and updates the secret.

```mermaid
flowchart LR
    API[Backend API] -->|Read application secret| SM[Secrets Manager]
    API -->|Connect| DB[Private RDS]
    SM -->|Schedule| L[Rotation Lambda]
    L -->|Change and test password| DB
    L -->|Update secret| SM
```

AWS provides engine-specific rotation templates. The Secrets Manager console can create and deploy the function automatically in your account. It is not an internal RDS function. With Terraform or other IaC, provision the rotation function and associated resources. No custom rotation code is normally required for supported engines.

Configure IAM permissions, database and Secrets Manager network access (for example via a VPC endpoint), and a rotation schedule.

| Strategy | Behavior |
| --- | --- |
| Single user | Changes one user's password. Existing connections stay open; new connections can briefly fail during rotation. |
| Alternating users | Alternates between two equivalent database users; requires a separate privileged secret. Reduces authentication failures during rotation. RDS Proxy does not support this strategy. |

Cache secrets, refresh them on authentication failures and retry new connections appropriately. Do not retry non-idempotent business operations blindly.

## Database users and least privilege

Do not connect a backend using the master user.

| User | Responsibility | Permissions |
| --- | --- | --- |
| Master | Database administration and initial provisioning | Administrative |
| Application migrator | Schema migrations, e.g. EF Core migrations in the deployment pipeline | Required DDL and data migration privileges |
| Application backend | Runtime business operations | Required SELECT, INSERT, UPDATE, DELETE or procedure execution |

Use separate credentials and IAM access policies. Grant the runtime role access only to its own secret, not master or migration credentials. The master password can be managed by RDS; the application password can be rotated with a Lambda. Run migrations separately using the migration identity.

## IAM database authentication (passwordless)

Supported by eligible RDS PostgreSQL, MySQL and MariaDB configurations.

```mermaid
flowchart LR
    API[Backend with IAM role] --> SDK[AWS SDK generates signed token]
    SDK -->|Token used as password over TLS| DB[RDS application user]
```

- Enable IAM DB authentication, configure the application database user for IAM, and grant the workload role scoped `rds-db:connect` permission.
- Tokens are valid for 15 minutes when opening a connection; expiration does not terminate established sessions.
- No permanent application password or rotation Lambda is required.
- Use connection pooling or RDS Proxy where appropriate; assess connection rates and engine support.

## KMS encryption key rotation

- KMS protects RDS storage, backups and snapshots through envelope encryption.
- AWS-managed KMS keys rotate annually. Eligible customer-managed symmetric KMS keys support automatic rotation every 90–2,560 days (365 days by default).
- Rotating key material preserves the key ID, ARN and permissions; older material remains available to decrypt existing data.
- Rotation does not re-encrypt existing data or rotate the underlying data keys.
- Replacing the KMS key itself is different: an existing RDS DB instance cannot switch keys in place. Migrate to a new instance using a supported snapshot/restore, replica or blue/green method.
- Keep old keys available for backups that still require them.

## TLS certificate rotation

RDS can automatically rotate the server certificate with supported certificate authorities. Engine/version support determines whether a restart is required. CA replacement is a separate operation: update client trust bundles before switching the CA.

## References

- [RDS master password management](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [Master user privileges and least privilege](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.MasterAccounts.html)
- [Secrets Manager database rotation setup](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html)
- [Rotation strategies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html)
- [IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)
- [KMS key rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [RDS encryption](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html)
- [RDS TLS certificate rotation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL-certificate-rotation.html)
