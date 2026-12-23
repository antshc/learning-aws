# 2. Networking

**Goal:** Understand how traffic enters, leaves and moves between AWS workloads, and select connectivity based on business and security requirements.

## Terminology

| Term | Explanation | Example |
| --- | --- | --- |
| CIDR | Represents an IP range using a network prefix and prefix length. A shorter IPv4 prefix contains more addresses; AWS reserves some addresses within each IPv4 subnet. | A VPC with 10.0.0.0/16 and a subnet with 10.0.1.0/24. |
| Subnet | A range of IP addresses inside a VPC, located in a single AZ. Separating workloads into subnets enables different routing and network filtering arrangements. | Application and database subnets in two AZs. |
| Network interface / NIC | A physical or virtual network adapter that connects a workload to a network and sends and receives packets. In AWS, an Elastic Network Interface (ENI) is the virtual adapter connecting a resource to a VPC subnet; it carries private IP addresses, a MAC address and associated security groups. | An EC2 instance communicates with RDS through its ENI in a private subnet. |
| Route table | Maps destination network prefixes to targets, such as a gateway or connection. The most specific matching route generally determines the path, subject to AWS route priorities. | Default IPv4 route 0.0.0.0/0 points to an Internet Gateway for a public subnet. |
| Public subnet | Has a route to an Internet Gateway. A resource still needs suitable public addressing and allowed traffic to communicate directly over IPv4 with the internet. | Internet-facing ALB. |
| Private subnet | Has no direct Internet Gateway route. Workloads can initiate outbound connections using a NAT Gateway or privately access supported services through endpoints. | An ECS backend that calls a payment API. |
| Isolated subnet | Has no route outside the intended private networks. Use it for resources that do not require internet access. | A database accessed only from the application tier. |
| DNS | Resolves names to network destinations and supports service discovery. AWS also offers private DNS namespaces and resolvers for VPC connectivity. | api.example.com resolves to an ALB. |
| Load balancing | Distributes incoming requests or connections across healthy targets. It supports resilience and horizontal scaling without exposing individual servers. | ALB distributes traffic to ECS tasks. |
| Private connectivity | Connects workloads or services without requiring traffic to traverse the public internet. Options differ in routing scope, ownership and exposure. | S3 gateway endpoint or interface endpoint to an AWS API. |
| Stateful vs stateless filtering | Stateful filtering tracks connections so responses can be allowed automatically. Stateless filtering evaluates each direction independently. | A security group versus a network ACL. |

## AWS services and components

| Service | Explanation and usage | Azure equivalent |
| --- | --- | --- |
| [VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) | Logically isolated virtual network that defines address ranges, subnets, gateways and routes. Use it to establish connectivity boundaries for workloads. | Virtual Network |
| [Elastic Network Interface (ENI)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html) | Virtual network adapter created within a VPC subnet. It provides the workload's network identity (private IP addresses and MAC address) and security group associations. EC2 has a primary ENI; supported secondary ENIs may be detached and attached to another instance in the same AZ while retaining their attributes. Managed services such as interface VPC endpoints and ECS tasks can also use ENIs. | Network Interface (NIC) |
| [Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) | Provides internet connectivity for eligible VPC resources when routing, addressing and security permit it. Internet-facing components use this path. | No direct equivalent |
| [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) | A public NAT Gateway lets private IPv4 workloads initiate outbound internet connections without exposing them to unsolicited inbound internet traffic. Consider availability topology and data processing cost. | NAT Gateway |
| [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html) | Gateway endpoints support S3 and DynamoDB; interface endpoints use private network interfaces and AWS PrivateLink. Connect to supported services or exposed endpoints without public internet paths. | Service Endpoint / Private Endpoint |
| [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) | Stateful allow-list firewall rules on resource network interfaces. Use security group references to allow backend access from the load balancer, not arbitrary clients. | Network Security Group (approximate) |
| [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) | Stateless subnet-level rules support both allow and deny decisions. Return traffic must be permitted separately; use them for subnet-wide filtering. | Network Security Group (approximate) |
| [Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) | Managed DNS with public and private hosted zones, routing policies and health checks where supported. Route customer-facing names to application endpoints. | Azure DNS / Traffic Manager |
| [Application Load Balancer (ALB)](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) | Routes HTTP/HTTPS requests based on hostnames, paths and other request properties. Useful for web applications and multiple APIs behind a shared endpoint. | Application Gateway |
| [Network Load Balancer (NLB)](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html) | Distributes transport-layer connections, including TCP and UDP workloads, with static IPs per enabled AZ. Use when application-layer routing is unnecessary or unsuitable. | Azure Load Balancer |
| [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) | CDN that caches eligible content at edge locations and forwards requests to origins such as S3 or ALB. Use it to reduce latency and origin load, with deliberate cache policies. | Azure Front Door |
| VPC peering / Transit Gateway | Peering connects two VPCs through non-transitive private routes. Transit Gateway provides centralized routing between multiple networks; both require non-overlapping addressing for typical routed connectivity. | VNet peering / Virtual WAN |
| Site-to-Site VPN / Direct Connect | VPN creates encrypted connectivity over network infrastructure such as the internet; Direct Connect provides dedicated connectivity via a provider or connection. Direct Connect alone does not imply encryption. | VPN Gateway / ExpressRoute |

## AWS networking restrictions

- **Account:** Can contain resources across multiple regions.
- **Region:** Contains multiple AZs and VPCs.
- **VPC:** Belongs to one region; spans multiple AZs. Different VPCs are isolated by default, regardless of account or region.
- **Subnet:** Belongs to one VPC and one AZ; CIDR ranges cannot overlap within a VPC.
- **ENI:** Belongs to one subnet; attaches to EC2 within the same AZ.
- **Route Table:** Belongs to one VPC; serves multiple subnets.
- **Security Group:** Stateful, allow-only rules.
- **NACL:** Stateless, subnet-level allow and deny rules.
- **Internet Gateway:** One per VPC.
- **VPC Peering:** Connects two VPCs across accounts or regions; no overlapping CIDRs or transitive routing.
- **Transit Gateway:** Regional routing hub connecting multiple networks; supports inter-region peering.
- **AWS Cloud WAN:** Centrally managed global network connecting VPCs and external networks across regions.
- **Site-to-Site VPN:** Connects external networks to AWS through two encrypted tunnels, supporting Azure-to-AWS, on-premises-to-AWS and other cross-cloud connections.

## Comparisons

| Choice | Decision criteria |
| --- | --- |
| ALB vs NLB | ALB for HTTP routing and web APIs; NLB for transport-level workloads or static-IP requirements. |
| Security group vs NACL | Security groups protect individual interfaces using stateful rules; NACLs apply stateless filtering at subnet boundaries. |
| NAT Gateway vs VPC endpoint | NAT for general internet-bound traffic; endpoints for supported private service connections. Check service support and compare cost. |
| Peering vs Transit Gateway | Peering for simple direct VPC connectivity; Transit Gateway when a central routing hub is justified by multiple networks. |

## Practical example — private e-commerce backend

```mermaid
flowchart TD
    Client[Customer] --> DNS[Route 53]
    DNS -. resolves name .-> ALB
    Client --> ALB
    subgraph VPC
        subgraph Public subnets
            ALB[Internet-facing ALB]
            NAT[NAT Gateway]
        end
        subgraph Private application subnets
            APP[ECS / Fargate]
        end
        subgraph Isolated database subnets
            DB[RDS]
        end
        ALB --> APP
        APP --> DB
        APP --> NAT
        APP --> EP[S3 gateway endpoint]
    end
    NAT --> PAYMENT[Payment provider API]
    EP --> S3[S3]
```

Deploy redundant components across two AZs when required by the availability target; the diagram groups subnets by purpose. The ALB accepts HTTPS, tasks accept traffic only from its security group, and RDS accepts database traffic only from the application security group. The backend calls the payment provider through NAT and accesses S3 privately through the endpoint.

**Exercise:** Sketch the address ranges, per-subnet routes and security rules; trace browser-to-database and application-to-payment traffic. Explain how each flow behaves if one AZ fails.

For additional cases, see [AWS networking — practical architecture examples](02-networking-examples.md): single-VPC subnets, multi-AZ deployment, VPC peering, Site-to-Site VPN and Transit Gateway.

## Knowledge checklist

- [ ] Calculate CIDR ranges and explain public, private and isolated subnets.
- [ ] Explain how ENIs connect workloads to a subnet and how IP addresses and security groups are associated with them.
- [ ] Trace requests through DNS, load balancers and routing.
- [ ] Explain stateful and stateless filtering.
- [ ] Select ALB or NLB, NAT or a VPC endpoint.
- [ ] Explain multi-AZ networking and distinguish peering, transit and hybrid connectivity.

## References

- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [Configure route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
