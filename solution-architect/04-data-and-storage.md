# 4. Data and storage

**Goal:** Choose storage and databases based on access patterns, consistency, durability, latency, capacity and recovery requirements.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| Object storage | Stores complete objects accessed by keys through an API, rather than a mounted disk or filesystem. It suits unstructured data, backups and documents. | Store invoice PDFs in S3. |
| Block storage | Presents a volume containing addressable blocks, like a virtual disk. A workload can format it with a filesystem or use it for database storage. | An EBS volume for a VM's database. |
| File storage | Provides a shared directory and file abstraction through a filesystem protocol. It suits multiple clients that need familiar file operations. | Several EC2 instances mount the same NFS share. |
| Relational database | Organizes data into related tables with constraints, SQL and transactions. Use it when relationships, flexible queries and transactional integrity dominate. | Orders, order lines and payment records. |
| Key-value / document database | Stores items accessed primarily through keys and predefined access patterns. Schema flexibility does not remove the need for deliberate data modeling and partition design. | Fetch all items for a shopping cart by customer ID. |
| Partition key | Distributes data and access across partitions in systems such as DynamoDB. A poorly chosen key creates skew or concentrated throughput. | Distribute orders using customer ID when access patterns support it. |
| Consistency | Defines when writes become visible to reads and how concurrent operations are observed. Strong consistency may matter for correctness; eventual consistency can fit asynchronously updated views. | An order details read must reflect a confirmed update; analytics can lag. |
| Cache | Stores reusable derived or frequently accessed data in a faster tier. Choose expiration, invalidation and fallback behavior; cached data can become stale. | Cache a product catalog for 60 seconds. |
| Replication | Copies data between locations or nodes to improve resilience, locality or read throughput. Replication is not a substitute for backups because corruption or deletion may also replicate. | Database replica in another AZ. |
| Backup and PITR | A backup captures recoverable data; point-in-time recovery restores to a supported earlier time. Test restoration and determine backup retention from recovery requirements. | Restore a database to just before an erroneous application update. |
| Durability vs availability | Durability concerns retaining data; availability concerns accessing it when needed. Data can remain intact during an outage that temporarily prevents reads. | A stored object survives an incident even if the application is unavailable. |
| IOPS vs throughput | IOPS measures operation count per second; throughput measures bytes per second. Workload request size and latency determine which constraint matters. | Random database reads versus sequential bulk backup traffic. |

## AWS services

| Service | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) | Object storage with bucket/key addressing, versioning, storage classes and lifecycle policies. Store documents, static assets, logs and backups; select classes using access frequency and retrieval costs. | Blob Storage |
| [EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html) | Persistent block volumes primarily for EC2, scoped to an AZ. Select volume types based on capacity, IOPS and throughput; snapshots support backup and recovery. | Managed Disks |
| [EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html) | Managed elastic NFS file storage that multiple compatible clients can mount. Useful for shared file access; choose regional or One Zone storage based on resilience needs. | Azure Files (NFS) |
| [RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) | Managed relational engines with automated backups, maintenance and availability options. You still manage schema, queries, access and application-side performance. | Azure SQL / Database for PostgreSQL or MySQL |
| [Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html) | AWS relational database compatible with MySQL or PostgreSQL, using distributed cluster storage and supported replication/failover configurations. Evaluate workload fit, compatibility and cost against standard RDS engines. | No direct equivalent |
| [DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) | Managed key-value and document database with on-demand or provisioned capacity options. Design primary keys and indexes around access patterns; transactions and strongly consistent reads are supported in defined scenarios. | Cosmos DB (approximate) |
| [ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) | Managed in-memory data store/cache with supported engines such as Valkey, Redis OSS and Memcached. Use for low-latency reusable data; design TTLs, invalidation, availability and recovery. | Azure Managed Redis (approximate) |

## Comparisons

| Choice | Decision criteria |
| --- | --- |
| S3 vs EBS vs EFS | S3 for keyed objects and API access; EBS for block volumes; EFS for shared NFS files. |
| RDS vs Aurora | RDS for conventional managed relational engines (including SQL Server, Oracle and MariaDB) and instance-based storage/replication; Aurora for MySQL/PostgreSQL-compatible workloads needing distributed shared storage (six copies across three AZs), up to 15 read replicas or Serverless compute scaling. Benchmark performance, availability and cost. |
| RDS/Aurora vs DynamoDB | Relational for SQL, relationships and complex queries; DynamoDB for known key-based access patterns and managed scale. DynamoDB transactions exist but differ from relational modeling. |
| Multi-AZ vs read replica | Multi-AZ configurations primarily address availability, although some also support readable replicas. Read replicas address read scaling and can lag; they are not automatically a failover strategy. |
| Cache vs database | Cache for faster repeat access; database for authoritative state. Avoid using cached values as the sole authority for critical decisions. |

## Practical example — e-commerce data architecture

```mermaid
flowchart LR
    API[Order API] --> RDS[RDS / Aurora - orders]
    API --> DDB[DynamoDB - carts]
    API --> CACHE[ElastiCache - catalog]
    CACHE -. cache miss handled by API .-> API
    API --> S3[S3 - invoice PDFs]
    RDS --> B[Automated backups]
```

The order service needs atomic updates across orders and line items, so a relational store is appropriate. A cart store uses customer-based lookups; a product catalog cache avoids repeated reads. Invoice binaries live in object storage while the database retains their object keys and ownership metadata.

**Exercise:** Define read/write patterns, consistency requirements and partition keys; choose storage classes and backup retention. Simulate an empty cache and a database restore; record actual recovery time.

For the detailed database architecture comparison, see [Amazon RDS vs Amazon Aurora](04-rds-vs-aurora.md).

For recovery strategies, PITR, Multi-AZ failover and service-specific protection, see [Amazon S3, RDS, DynamoDB — Backup, replication and recovery](04-backup-and-recovery.md).

## Knowledge checklist

- [ ] Explain object, block and file storage and their use cases.
- [ ] Select relational or NoSQL based on access patterns and correctness.
- [ ] Explain partitioning, replication, indexing, caching and backup.
- [ ] Distinguish durability from availability and IOPS from throughput.
- [ ] Design a recovery strategy and validate restoration.

## References

- [Choosing an AWS storage service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-storage-service.html)
- [AWS database services](https://aws.amazon.com/products/databases/)
