# Amazon RDS vs Amazon Aurora

The fundamental difference is the **database storage and replication architecture**, not SQL functionality.

Both offer managed relational databases, SQL queries, transactions, backups and high availability. Aurora is an AWS-designed database engine available through Amazon RDS. In this comparison, standard RDS refers to non-Aurora managed relational database engines, while Aurora refers to conventional Aurora MySQL-compatible and PostgreSQL-compatible clusters, not Aurora DSQL.

## 1. Amazon RDS — conventional database architecture

### Multi-AZ instance deployment

```mermaid
flowchart TD
    APP[Application] --> PRIMARY
    subgraph A["Availability Zone A"]
        PRIMARY[Primary database]
        PS[(Primary storage)]
        PRIMARY --> PS
    end
    subgraph B["Availability Zone B"]
        STANDBY[Standby database]
        SS[(Standby storage)]
        STANDBY --> SS
    end
    PRIMARY -->|Synchronous replication| STANDBY
```

- Supports MySQL, PostgreSQL, MariaDB, Oracle, SQL Server and Db2.
- Typically uses database instances with their own allocated storage; implementation details vary by engine.
- AWS manages underlying infrastructure, configured backups, maintenance and monitoring.
- A traditional Multi-AZ instance deployment has a standby database for automatic failover.
- The standby cannot serve read traffic; separate read replicas can be added for read scaling where supported.

### Multi-AZ DB cluster deployment

```mermaid
flowchart TD
    APP[Application] --> W[Writer endpoint]
    APP --> R[Reader endpoint]
    subgraph A["Availability Zone A"]
        P[Writer]
        PS[(Storage)]
        P --> PS
    end
    subgraph B["Availability Zone B"]
        R1[Readable standby 1]
        S1[(Storage)]
        R1 --> S1
    end
    subgraph C["Availability Zone C"]
        R2[Readable standby 2]
        S2[(Storage)]
        R2 --> S2
    end
    W --> P
    R --> R1
    R --> R2
    P -. semisynchronous replication .-> R1
    P -. semisynchronous replication .-> R2
```

For supported MySQL and PostgreSQL versions, RDS also offers a Multi-AZ DB cluster with one writer and two readable standby instances across three AZs. These readers provide read scaling and can be promoted automatically during failover. They maintain separate data copies using database-engine replication, unlike Aurora's shared cluster storage.

## 2. Amazon Aurora — distributed shared storage architecture

```mermaid
flowchart TD
    APP[Application] --> WE[Writer endpoint]
    APP --> RE[Reader endpoint]
    WE --> W[Writer instance]
    RE --> R1[Reader instance A]
    RE --> R2[Reader instance B]
    W --> VOL
    R1 --> VOL
    R2 --> VOL
    subgraph STORAGE[Distributed shared storage]
        VOL[Logical cluster volume]
        subgraph A["Availability Zone A"]
            A1[(Copy 1)]
            A2[(Copy 2)]
        end
        subgraph B["Availability Zone B"]
            B1[(Copy 3)]
            B2[(Copy 4)]
        end
        subgraph C["Availability Zone C"]
            C1[(Copy 5)]
            C2[(Copy 6)]
        end
        VOL --- A1 & A2 & B1 & B2 & C1 & C2
    end
```

Illustrative logical architecture: the database instances can be placed in different AZs. The storage replication is managed independently from compute instance placement.

- Compatible with MySQL and PostgreSQL.
- Compute and persistent storage are separated.
- Storage is replicated across six storage nodes in three AZs.
- Writer and reader instances share the same distributed cluster volume.
- Supports up to 15 Aurora read replicas per standard cluster.
- Readers can become the writer during automatic failover.
- Storage redundancy exists even with a single database instance; deploy readers in separate AZs for compute failover readiness.
- The reader endpoint distributes new read connections among available readers. Applications should send writes to the writer endpoint and use it for reads that require current committed state.

## 3. Core differences

| Feature | Standard RDS | Aurora |
| --- | --- | --- |
| Database engine | Conventional relational engines | AWS-designed MySQL/PostgreSQL-compatible engine |
| Storage | Instance-oriented storage and replication | Distributed shared storage |
| Storage scaling | Configured capacity, optional autoscaling where supported | Automatically grows with data within service limits |
| Read scaling | Separate read replicas or readable Multi-AZ cluster standbys | Up to 15 shared-storage read replicas per standard cluster |
| High availability | Optional Multi-AZ instance or cluster deployment | Built-in storage redundancy; add readers for compute HA |
| Serverless compute | Conventional provisioned instances | Aurora Serverless |
| Global deployment | Cross-region read replicas where supported | Aurora Global Database |
| Cost | Often simpler for smaller workloads | Depends on compute, replicas, storage and I/O |

## 4. Business cases

### RDS — Internal business application

**Requirements:** PostgreSQL database, predictable workload, moderate traffic and straightforward availability requirements.

**Rationale:** Conventional managed PostgreSQL meets the requirements without adding unnecessary architecture complexity.

### Aurora — High-traffic e-commerce platform

**Requirements:** Thousands of concurrent customers, read-heavy product discovery, critical order transactions and strict availability requirements.

**Rationale:** Shared distributed storage, multiple readable replicas and automatic failover support demanding availability and read-throughput requirements. Test read-after-write consistency, failover behavior and writer capacity against checkout requirements.

### Aurora Serverless — Variable SaaS workload

**Requirements:** Unpredictable database demand, large differences between peak and idle usage, and limited capacity-planning requirements.

**Rationale:** Database compute capacity adjusts automatically within configured limits. Compare minimum and maximum capacity settings, scaling behavior and idle cost against provisioned alternatives.

### RDS SQL Server — Enterprise application migration

**Requirements:** Existing ASP.NET application using SQL Server, stored procedures and SQL Server-specific functionality.

**Rationale:** Aurora does not support the SQL Server engine. RDS for SQL Server is a managed option when the application requires engine compatibility.

## 5. Important for the AWS exam

- **Oracle, SQL Server or MariaDB required:** RDS.
- **Distributed shared storage:** Aurora.
- **Six storage copies across three AZs:** Aurora.
- **Up to 15 shared-storage read replicas:** Aurora.
- **Automatic database compute capacity scaling:** Aurora Serverless.
- **Global database with low-latency cross-region replication:** Aurora Global Database.
- **Standby for failover, not read scaling:** Traditional RDS Multi-AZ instance deployment.
- **Two readable failover standbys across three AZs:** RDS Multi-AZ DB cluster deployment.

**Do not assume Aurora is always faster or cheaper.** Benchmark transaction throughput, query latency, replication lag, failover duration and actual infrastructure cost against your workload requirements. Test engine compatibility and extensions before migrating.

## References

- [Amazon Aurora vs Amazon RDS](https://aws.amazon.com/compare/aurora-and-rds/)
- [RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [RDS Multi-AZ DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)
- [Aurora DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.html)
- [Aurora storage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)
- [Aurora high availability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)
- [How Aurora Serverless works](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html)
- [Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)

[Back to Chapter 4 — Data and storage](04-data-and-storage.md)
