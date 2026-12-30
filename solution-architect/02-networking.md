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

## Scalable web architecture: Route 53 → CloudFront → ALB → ECS

**Business case:** A public React frontend and horizontally scalable ASP.NET Core API.

| Component | Configuration and responsibility |
| --- | --- |
| Route 53 | Public hosted zone; alias A record (and AAAA for IPv6) pointing to CloudFront. DNS resolves the name; it does not proxy HTTP traffic. |
| CloudFront | Distribution with S3 (optional static frontend) and ALB origins. Route `/api/*` to ALB; disable caching for authenticated API requests and forward authorization headers, cookies and query strings as needed. |
| ACM | Viewer certificate in `us-east-1` for CloudFront; regional certificate for the ALB HTTPS listener. |
| ALB | HTTPS listener on port 443, path-based routing, IP target group on port 8080, health check on `/health`, deployed across at least two AZs. |
| ECS Fargate | Cluster, task definition (image, CPU, memory, roles, ports), service and ECR image repository. Run tasks in private subnets without public IPs. ECS automatically registers and deregisters task IPs with the ALB target group. |
| Application Auto Scaling | ECS service target tracking based on CPU, memory or ALB requests per target. |

**Request flow:**

1. Route 53 resolves `example.com` to CloudFront.
2. The client sends an HTTPS request to CloudFront. A cache hit returns immediately for cacheable content.
3. On a cache miss or non-cacheable API request, CloudFront forwards HTTPS to the ALB.
4. ALB selects a healthy task from its target group and forwards HTTP or HTTPS.
5. The task executes the request and returns the response through ALB and CloudFront.

**Scaling example:** 2–10 ECS tasks, CPU target 60%, scale-out cooldown 60 seconds, scale-in cooldown 300 seconds. Application Auto Scaling changes the desired task count; ECS starts or stops tasks and updates the target group. ALB and CloudFront scale as managed services. Fargate manages compute capacity; ECS on EC2 also needs underlying instance capacity. Tune the example values using load tests. `ALBRequestCountPerTarget` is measured in requests per minute per target.

**Network protection:** Allow task ingress only from the ALB security group. Prefer an internal ALB with CloudFront VPC origins where supported, or protect an internet-facing origin with the CloudFront managed prefix list and a secret origin header checked by the ALB. Provide private tasks with required outbound connectivity through NAT or VPC endpoints.

### Internal ECS HTTP communication

| Option | Business case | Load balancing |
| --- | --- | --- |
| Same task / localhost | Tightly coupled application and sidecar sharing a lifecycle | None |
| Direct private IP | Fixed endpoint or troubleshooting; task IPs can change | None |
| AWS Cloud Map | Lightweight service discovery via private DNS | Client-side DNS selection |
| ECS Service Connect | Independently scaled microservices using short names such as `http://payments:8080` | Managed task-side proxies |
| Internal ALB | Shared private endpoint for ECS and other VPC workloads | ALB target groups |

Use private subnets and explicit security group references to restrict callers. These controls are not application identity verification. HTTP is unencrypted; use TLS and workload authentication where the threat model requires them.

## Authentication offloading and TLS termination

Cognito issues tokens. Authentication can be enforced at the ALB, API Gateway, a sidecar, or ASP.NET Core itself. Resource-level authorization (for example, whether a customer owns an order) remains a business application responsibility.

### 1. ALB + Cognito — employee administration portal

- **Business case:** Internal HR system, employee dashboard or server-rendered administration portal.
- **Rationale:** ALB manages browser login redirects and session cookies without application-level OAuth implementation.
- **Request flow:** Client — HTTPS → CloudFront — HTTPS → ALB — HTTP → ECS.
- **Protocol transition:** CloudFront: HTTPS → HTTPS; ALB: HTTPS → HTTP.
- **AWS:** Cognito User Pool, ALB `authenticate-cognito` HTTPS listener action, ECS, ACM.
- **ASP.NET Core NuGet:** None for basic access gating; `Microsoft.IdentityModel.JsonWebTokens` can verify ALB-signed `x-amzn-oidc-data` claims. Verify the signature and expected ALB ARN before trusting identity.

### 2. ALB JWT validation — public and partner APIs

- **Business cases:** React e-commerce SPA, mobile API, partner logistics integration and machine-to-machine API.
- **Rationale:** Reuse the ALB to validate bearer tokens acquired by clients, rather than deploying another gateway or proxy. Both user-issued (Authorization Code + PKCE) and machine-issued (Client Credentials) access tokens are supported if they meet validation requirements.
- **Request flow:** Client — HTTPS → CloudFront — HTTPS → ALB — HTTP → ECS.
- **Protocol transition:** CloudFront: HTTPS → HTTPS; ALB: HTTPS → HTTP.
- **AWS:** Cognito User Pool, ALB JWT validation on an HTTPS listener, ECS, ACM. Configure issuer, JWKS endpoint, and appropriate additional claims (client ID, token type, API audience where present, and scopes). ALB supports RS256 and forwards the original token.
- **ASP.NET Core NuGet:** None for basic access gating; `Microsoft.IdentityModel.JsonWebTokens` for independent verification if needed.

### 3. API Gateway — public e-commerce API platform

- **Business case:** A shared API consumed by React, mobile apps and third-party partners.
- **Rationale:** Centralized JWT authentication, route-level scopes, throttling and API monitoring.
- **Request flow:** Client — HTTPS → API Gateway — HTTP via VPC Link → internal ALB — HTTP → ECS.
- **Protocol transition:** API Gateway: HTTPS → HTTP; ALB: HTTP → HTTP.
- **AWS:** Cognito User Pool, API Gateway HTTP API JWT authorizer, VPC Link, internal ALB, ECS. Configure required route scopes.
- **ASP.NET Core NuGet:** None for infrastructure authentication; optionally custom middleware to build user context from authenticated claims explicitly mapped to trusted headers.

### 4. Authentication sidecar — heterogeneous microservices

- **Business case:** Insurance platform with .NET, Python and Java services sharing authentication policies.
- **Rationale:** Reusable, language-independent authentication, portable across ECS, Kubernetes and on-premises environments.
- **Request flow:** Client — HTTPS → CloudFront — HTTPS → ALB — HTTP → sidecar — localhost HTTP → backend.
- **Protocol transition:** ALB: HTTPS → HTTP; sidecar: HTTP → HTTP.
- **AWS:** Cognito User Pool, ALB, ECS task with proxy and backend containers, ACM.
- **Proxy options:** Envoy JWT authentication filter, OAuth2 Proxy (browser/session use or explicitly configured bearer validation), or YARP.
- **ASP.NET Core NuGet (YARP proxy only):** `Yarp.ReverseProxy`, `Microsoft.AspNetCore.Authentication.JwtBearer`. No authentication package required in the business application for basic access gating. Bind the backend to loopback to prevent network bypass.

### 5. Backend JWT validation — multi-tenant SaaS

- **Business case:** Project management SaaS with organization membership, project roles and resource-level permissions.
- **Rationale:** Direct access to validated claims and ASP.NET Core authorization policies; no additional infrastructure or sidecars.
- **Request flow:** Client — HTTPS → CloudFront — HTTPS → ALB — HTTP → ECS.
- **Protocol transition:** ALB: HTTPS → HTTP; application receives HTTP.
- **AWS:** Cognito User Pool, CloudFront, ALB, ECS, ACM.
- **ASP.NET Core NuGet:** `Microsoft.AspNetCore.Authentication.JwtBearer`; built-in `AddAuthentication`, `AddJwtBearer`, `AddAuthorization`, `IAuthorizationHandler` and `[Authorize]`. Validate issuer, signature, expiration, intended client/audience, access-token type and required scopes. Cognito access tokens may use `client_id` instead of `aud`.

### 6. Backend JWT validation with backend HTTPS — encrypted internal traffic

- **Business case:** Banking, healthcare or other applications requiring encrypted traffic on every network hop.
- **Rationale:** Keep internal application traffic encrypted while retaining application-level authentication and authorization.
- **Request flow:** Client — HTTPS → CloudFront — HTTPS → ALB — HTTPS → ECS.
- **Protocol transition:** CloudFront: HTTPS → HTTPS; ALB: HTTPS → HTTPS (terminates TLS and establishes a new TLS connection).
- **AWS:** Cognito User Pool, CloudFront, ALB HTTPS target group, ECS, ACM.
- **ASP.NET Core:** `Microsoft.AspNetCore.Authentication.JwtBearer`, built-in Kestrel HTTPS and server certificate provisioning. ALB does not validate target certificates; use additional controls when authenticated backend identity is required.

**Security considerations:** TLS termination and authentication placement are independent decisions. Prefer HTTPS across network hops carrying sensitive data or bearer tokens. Plain HTTP is an illustrative configuration, not a universal recommendation. Restrict backend access to the trusted gateway or proxy; overwrite/remove caller-supplied identity headers and prevent bypass paths. Do not cache personalized API responses. The examples describe alternative patterns, not components that must all be deployed together.


## Knowledge checklist

- [ ] Calculate CIDR ranges and explain public, private and isolated subnets.
- [ ] Explain how ENIs connect workloads to a subnet and how IP addresses and security groups are associated with them.
- [ ] Trace requests through DNS, load balancers and routing.
- [ ] Explain stateful and stateless filtering.
- [ ] Select ALB or NLB, NAT or a VPC endpoint.
- [ ] Explain multi-AZ networking and distinguish peering, transit and hybrid connectivity.

- [ ] Explain CloudFront-to-ALB-to-ECS routing, target registration and scaling.
- [ ] Compare infrastructure and application authentication, TLS termination and private service connectivity.

## References

- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [Configure route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Route 53 alias to CloudFront](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html)
- [Restrict ALB access from CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
- [ECS with ALB](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html)
- [ECS target tracking scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/target-tracking-create-policy.html)
- [ECS service connectivity](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/networking-connecting-services.html)
- [ALB user authentication](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-authenticate-users.html)
- [ALB JWT verification](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-verify-jwt.html)
- [API Gateway JWT authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [API Gateway private integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-private.html)
- [Cognito token validation](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)
- [ASP.NET Core JWT bearer authentication](https://learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication)
- [YARP authentication and authorization](https://learn.microsoft.com/aspnet/core/fundamentals/servers/yarp/authn-authz)
