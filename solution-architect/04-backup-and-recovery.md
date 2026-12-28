# Amazon S3, RDS, DynamoDB — Backup, replication and recovery

## Recovery objectives

- **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.
- **RTO (Recovery Time Objective):** Maximum acceptable service downtime.
- **Backup:** Preserves recoverable historical data.
- **Replication:** Maintains a copy of live data for availability or disaster recovery. Deletion or corruption can also propagate.

## Cold vs Warm vs Hot recovery

| Strategy | Recovery region before failure | Recovery action | Typical RPO | Typical RTO | Relative cost |
| --- | --- | --- | --- | --- | --- |
| Cold (backup and restore) | Backups; application not running | Deploy infrastructure and restore data | Hours | Hours | Low |
| Pilot Light | Core infrastructure and replicated data | Start or deploy application | Minutes | Tens of minutes | Low–medium |
| Warm Standby | Functional application at reduced capacity | Scale up and redirect traffic | Seconds | Minutes | Medium |
| Hot Standby | Full-capacity environment awaiting failover | Fail over data services as needed and redirect traffic | Depends on replication | Seconds–minutes | High |
| Active-Active | Both regions serve production traffic | Redirect traffic from failed region | Near zero | Potentially zero | High |

RPO and RTO are indicative, not guarantees; validate them under realistic failure conditions.

**Example:** An order API requires 10 EC2 instances and an RDS database. Cold restores the database and deploys 10 instances; Pilot Light keeps a database replica but deploys compute during recovery; Warm Standby runs two instances and scales to 10; Hot Standby maintains all 10 ready; Active-Active serves customers from both regions.

## PITR vs Multi-AZ failover

| | PITR (Point-in-Time Recovery) | Multi-AZ failover |
| --- | --- | --- |
| Purpose | Recover historical data after accidental deletion or corruption | Maintain service availability during infrastructure or AZ failure |
| Mechanism | Restore a selected time within backup retention | Automatically switch to a healthy standby or eligible replica in another AZ |
| Data | Earlier recoverable state | Latest replicated state |
| Example | Orders deleted at 10:00; restore to 09:59 | Primary RDS instance fails; RDS promotes standby |
| Limitation | Restore takes time; application may need to switch to a new resource | Does not undo bad writes or protect against an entire regional outage |

For a conventional RDS Multi-AZ DB instance, AWS maintains a synchronous standby and updates the database endpoint to point to the promoted instance. Applications must reconnect. Multi-AZ DB clusters have readable standbys.

## Amazon S3

- **Versioning:** Retain object versions; recover overwritten objects or remove delete markers to recover deleted objects.
- **Replication:** Same-Region Replication (SRR) or Cross-Region Replication (CRR) copies objects asynchronously to another bucket, optionally in another account. Enable versioning on both buckets; use Batch Replication for existing objects.
- **AWS Backup:** Continuous backups support PITR up to 35 days; periodic backups support longer retention. Copies of continuous S3 backups to another region or account are snapshot recovery points, not PITR.
- **Object Lock:** Protect object versions against deletion or modification using retention policies or legal holds.
- **Recovery:** Restore an object version, restore a historical backup to a separate bucket, or redirect the application to a replica bucket after regional failure.

## Amazon RDS

- **Automated backups:** Database snapshots and transaction logs enable PITR for up to 35 days when configured.
- **Manual snapshots:** Retain selected recovery points until deleted; copy to another region for disaster recovery.
- **Multi-AZ:** Automatically fail over within the region to a standby or eligible reader.
- **Read replicas:** Asynchronous replication for read scaling; cross-region replicas, where supported, can be promoted for disaster recovery. Cross-region automated backup replication is also available for supported configurations.
- **Recovery:** Restore a snapshot or PITR to a new database for logical data loss; promote a cross-region replica or restore backups if the primary region fails.

## Amazon DynamoDB

- **PITR:** Enable continuous backup with a configurable 1–35 day recovery window; restore to a new table.
- **On-demand backups:** Preserve selected recovery points for longer retention; manage schedules and copies using AWS Backup.
- **Multi-AZ:** DynamoDB automatically replicates regional table data across AZs; no customer-managed standby promotion is needed.
- **Global Tables:** Multi-active replicas in different regions; support eventual or strong multi-region consistency in supported configurations. Applications can redirect requests to a healthy regional replica.
- **Recovery:** Restore a new table after logical corruption, validate indexes and settings, then update the application; use Global Tables for regional failure.

## Solution Architect exam

| Failure | Suitable approach |
| --- | --- |
| Accidental S3 object deletion | S3 Versioning |
| Bad database update or mass deletion | PITR |
| RDS instance or AZ outage | Multi-AZ failover |
| Regional outage | Cross-region replication / Global Tables / cross-region backups plus application failover |
| Account compromise or ransomware | Isolated cross-account backups with immutability controls |

Validate restoration in an isolated environment, verify data integrity and application functionality, and measure actual RPO and RTO. Replication and high availability do not replace backups.

## AWS references

- [Disaster recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html)
- [S3 replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [S3 backups](https://docs.aws.amazon.com/aws-backup/latest/devguide/s3-backups.html)
- [RDS backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [RDS Multi-AZ failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)
- [DynamoDB PITR](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery_Howitworks.html)
- [DynamoDB Global Tables consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
