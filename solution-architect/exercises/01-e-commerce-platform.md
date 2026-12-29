# AWS Solution Architect — Practical exercise #1

**Difficulty:** Intermediate  
**Estimated time:** 20–30 minutes

## Business case — E-commerce platform

A retail company wants to migrate its online shopping platform from on-premises infrastructure to AWS.

The platform includes:

- React frontend.
- ASP.NET Core REST API.
- PostgreSQL database.
- Product images and invoice PDFs.
- Background order processing.
- Email notification service.

## Requirements

### 1. Compute and scalability

- Normal traffic: 200 requests/sec.
- Peak traffic: 2,000 requests/sec.
- Automatically scale based on demand.
- Minimize infrastructure management and idle costs.

### 2. Networking and security

- Frontend and API accessible over HTTPS.
- Database must not be publicly accessible.
- Backend services communicate privately.
- On-premises ERP system requires encrypted connectivity to AWS.
- Database credentials must be securely stored and rotated.

### 3. Data and storage

- Orders and payments require relational transactions.
- Shopping carts require fast key-based access.
- Product images must load quickly for international customers.
- Frequently accessed product information should be cached.

### 4. Messaging

- Orders must be processed asynchronously.
- Payment, inventory and notification services must process order events independently.
- Failed messages must be recoverable.
- Duplicate messages must not result in duplicate payments.

### 5. High availability and disaster recovery

- Survive an Availability Zone failure automatically.
- Recover from an entire region failure.
- **RPO:** Maximum 5 minutes.
- **RTO:** Maximum 30 minutes.
- Recover accidentally deleted database records and files.

### 6. Monitoring

- Monitor application errors and performance.
- Alert administrators about growing message backlogs.
- Track AWS infrastructure changes.
- Receive alerts when monthly spending exceeds the budget.

## Your assignment

Design the AWS architecture and provide:

- [ ] Architecture diagram.
- [ ] Selected AWS services and rationale for each.
- [ ] VPC, subnet and Availability Zone configuration.
- [ ] Communication flow between components.
- [ ] Scaling strategy.
- [ ] Authentication and security strategy.
- [ ] Backup, replication and disaster recovery strategy.
- [ ] Cost optimization decisions.

## Evaluation criteria

| Area | Points |
| --- | ---: |
| Compute and scalability | 15 |
| Networking | 15 |
| Data and storage | 15 |
| Messaging | 15 |
| Security | 15 |
| High availability and recovery | 15 |
| Monitoring and cost optimization | 10 |
| **Total** | **100** |

Submit your design for evaluation, including your reasoning and trade-offs.
