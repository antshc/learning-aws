# AWS networking — practical architecture examples

Companion to [Chapter 2 — Networking](02-networking.md). The following five cases illustrate how VPCs, subnets, VPC peering, Site-to-Site VPN and Transit Gateway fit together.

## 1. Single VPC — public and private subnets

**Business case:** Host an e-commerce application with a public API and a private database.

```mermaid
flowchart TD
    Internet[Internet] --> IGW[Internet Gateway]
    subgraph VPC["VPC — 10.0.0.0/16"]
        IGW --> ALB
        subgraph PUB["Public subnet — 10.0.1.0/24"]
            ALB[Load Balancer]
            NAT[NAT Gateway]
        end
        subgraph PRIV["Private subnet — 10.0.2.0/24"]
            API[Backend API]
        end
        subgraph DBNET["Isolated subnet — 10.0.3.0/24"]
            DB[(RDS Database)]
        end
        ALB --> API
        API --> DB
        API --> NAT
    end
    NAT --> IGW
```

- **VPC:** Defines the application's network boundary and IP address range.
- **Public subnet:** Hosts internet-facing infrastructure.
- **Private subnet:** Hosts backend services without direct internet exposure.
- **Isolated subnet:** Hosts the database without a default internet route.
- **NAT Gateway:** Enables the backend to initiate outbound internet connections.

| Subnet route table | Destination | Target |
| --- | --- | --- |
| Public | 0.0.0.0/0 | Internet Gateway |
| Private application | 0.0.0.0/0 | Public NAT Gateway |
| Isolated database | 10.0.0.0/16 | Local VPC routing |

All three route tables also have the local VPC route. Security groups restrict the ALB to application traffic and the database to its authorized application clients.

The diagram simplifies subnet placement to show the traffic path. For a regional internet-facing ALB and a typical RDS database subnet group, provide suitable subnets in at least two Availability Zones, as illustrated in Case 2.

## 2. Single VPC — multiple Availability Zones

**Business case:** Keep an API available when one Availability Zone fails.

```mermaid
flowchart TD
    User[Customer] --> IGW[Internet Gateway]
    subgraph VPC["VPC — 10.0.0.0/16"]
        IGW --> ALB[One regional Application Load Balancer]
        subgraph A["Availability Zone A"]
            subgraph PA["Public subnet — 10.0.10.0/24"]
                LA[ALB node A]
            end
            subgraph SA["Private subnet — 10.0.1.0/24"]
                API1[API Instance A]
            end
        end
        subgraph B["Availability Zone B"]
            subgraph PB["Public subnet — 10.0.20.0/24"]
                LB[ALB node B]
            end
            subgraph SB["Private subnet — 10.0.2.0/24"]
                API2[API Instance B]
            end
        end
        ALB -. spans .-> LA
        ALB -. spans .-> LB
        LA --> API1
        LB --> API2
    end
```

- A VPC spans multiple Availability Zones within a region.
- Each subnet belongs to exactly one Availability Zone.
- A single ALB spans the selected public subnets and directs requests to healthy application targets in the enabled AZs.
- No VPC peering is required for communication between subnets of the same VPC.

The arrows between individual nodes and API instances illustrate possible traffic paths, not a restriction to same-AZ routing. Real availability also depends on sufficient surviving capacity, healthy targets and resilient dependencies.

## 3. VPC peering — communication between applications

**Business case:** An order service and a payment service belong to different AWS accounts but need private communication.

```mermaid
flowchart LR
    subgraph A["AWS Account A"]
        subgraph V1["Orders VPC — 10.0.0.0/16"]
            O[Order API]
        end
    end
    subgraph B["AWS Account B"]
        subgraph V2["Payments VPC — 10.1.0.0/16"]
            P[Payment API]
        end
    end
    O <-->|Private traffic| PC[VPC Peering]
    PC <--> P
```

| Route table | Destination | Target |
| --- | --- | --- |
| Orders VPC application subnet | 10.1.0.0/16 | Peering connection |
| Payments VPC application subnet | 10.0.0.0/16 | Peering connection |

VPC peering:

- Enables communication using private IP addresses without traversing the public internet.
- Supports connections across AWS accounts and regions.
- Requires non-overlapping CIDR ranges, appropriate route tables and security rules.
- Is non-transitive: if A peers with B and B peers with C, A cannot use B to reach C through peering.

Both networks retain their own subnets, ownership and security boundaries. Only permit the service-to-service traffic actually required.

## 4. Site-to-Site VPN — on-premises to AWS

**Business case:** A cloud-hosted application needs access to a company's on-premises enterprise resource planning (ERP) system.

```mermaid
flowchart LR
    subgraph Office["On-premises — 192.168.0.0/16"]
        ERP[ERP System]
        ERP <--> CGW[Customer Gateway Device]
    end
    subgraph AWS["AWS VPC — 10.0.0.0/16"]
        VGW[Virtual Private Gateway]
        subgraph S["Private subnet"]
            API[Backend API]
        end
        VGW <--> API
    end
    CGW <-->|IPsec Tunnel 1| VGW
    CGW <-->|IPsec Tunnel 2| VGW
```

| Component | Purpose |
| --- | --- |
| Customer Gateway Device | Physical or software VPN router managed on the customer's side. |
| Customer Gateway (AWS resource) | AWS-side representation of the customer gateway device and its connection information. |
| Virtual Private Gateway (VGW) | AWS-side VPN termination attached to one VPC. |
| Site-to-Site VPN connection | Provides two encrypted IPsec tunnels. Configure both tunnels for redundancy. |

| Route | Destination | Target |
| --- | --- | --- |
| AWS application subnet | 192.168.0.0/16 | Virtual Private Gateway |
| On-premises network | 10.0.0.0/16 | VPN connection via customer gateway device |

The backend accesses the ERP system using private IP addresses through the encrypted connection. Configure the relevant routing (static or dynamic, as supported) and security rules. The two tunnels do not remove a single-device failure risk on the customer side.

## 5. Transit Gateway — enterprise hybrid network

**Business case:** Multiple applications across separate AWS accounts need access to shared services and on-premises infrastructure.

```mermaid
flowchart TD
    O["Orders VPC — 10.0.0.0/16"] <--> TGW[Transit Gateway]
    P["Payments VPC — 10.1.0.0/16"] <--> TGW
    S["Shared Services VPC — 10.2.0.0/16"] <--> TGW
    TGW <-->|Site-to-Site VPN| CGW[Customer Gateway Device]
    CGW <--> DC["On-premises Data Center — 192.168.0.0/16"]
```

Transit Gateway acts as a centralized routing hub for VPC attachments and on-premises connectivity. Unlike individual VPC peering connections, it can support transitive routing between attached networks when the relevant VPC and Transit Gateway route tables permit it.

Use separate Transit Gateway route tables and appropriate security controls to restrict access between production, development and shared services. Attachment to the same hub does not automatically imply that every network should be able to communicate with every other network.

## Summary

| Case | Main concept |
| --- | --- |
| 1. Public and private subnets | Isolate infrastructure and control internet access. |
| 2. Multi-AZ VPC | Deploy redundant workloads across physical failure domains. |
| 3. VPC peering | Privately connect two distinct VPCs. |
| 4. Site-to-Site VPN | Privately reach an on-premises network through encrypted tunnels. |
| 5. Transit Gateway | Centralize routing across multiple networks and hybrid connections. |

## References

- [Amazon VPC example for web and database servers](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-web-database-servers.html)
- [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)
- [How AWS Site-to-Site VPN works](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/)

[Back to Chapter 2 — Networking](02-networking.md)
