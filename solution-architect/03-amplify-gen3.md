# AWS Amplify Gen 3

AWS Amplify Gen 3 is a managed, serverless platform for developing, deploying and operating full-stack web applications, introduced on November 30, 2026.

It combines frontend hosting, backend services, PostgreSQL and authentication within a single platform.

## Key capabilities

- Frontend hosting and content delivery.
- Server-side rendering (SSR) and backend API routes.
- Managed PostgreSQL database.
- Built-in user authentication and authorization.
- Automatically generated Data API.
- Git-based CI/CD, deployment previews and rollback.
- Separate database branches for development and production environments.
- Integration with external AWS services, including S3, Bedrock and private VPC resources.

## Supported frameworks

| Framework | Supported capabilities |
| --- | --- |
| React + Vite | Frontend |
| Angular | Frontend |
| Vue | Frontend |
| Next.js | Frontend and backend |
| Nuxt | Frontend and backend |
| Astro | Frontend and backend |
| SvelteKit | Frontend and backend |

Server-side application code runs on **Node.js 24**.

Python, .NET, NestJS and Express.js are not natively supported as standalone backend runtimes. Deploy independent custom APIs using an appropriate compute service.

## Architecture patterns

### Integrated full-stack application

```mermaid
flowchart TD
    subgraph A[Amplify Gen 3]
        FE[Next.js Frontend] --> API[Backend API routes]
        FE --> AUTH[Managed Authentication]
        API --> DATA[Data API]
        DATA --> DB[(Managed PostgreSQL)]
    end
```

Suitable for SaaS applications, customer portals, dashboards and rapid product development.

### Separate frontend and backend

```mermaid
flowchart LR
    subgraph A[Amplify Gen 3]
        FE[React / Vite]
        AUTH[Authentication]
        DBAPI[Amplify Data API]
        DB[(Managed PostgreSQL)]
        FE --> AUTH
        DBAPI --> DB
    end
    subgraph B[ECS / Fargate / Beanstalk]
        API[Python / ASP.NET Core / NestJS]
    end
    FE --> API
    API --> DBAPI
```

Suitable for independently deployed backend applications, custom frameworks and complex business logic. Configure compatible authentication and authorized access to the Data API for the external service.

### AI agent application

```mermaid
flowchart LR
    subgraph A[Amplify Gen 3]
        FE[Web Application]
        AUTH[Authentication]
        DB[(Application Database)]
    end
    FE --> AG[AgentCore Runtime]
    AG --> LG[LangGraph]
    LG --> LLM[Foundation Model]
    LG --> KB[Knowledge Base]
```

Amplify manages the web application and its integrated backend services; AgentCore independently hosts and executes the AI agent. Configure the runtime's authorization and the client's identity flow explicitly.

## Amplify Gen 3 vs Elastic Beanstalk

| Feature | Amplify Gen 3 | Elastic Beanstalk |
| --- | --- | --- |
| Purpose | Integrated full-stack platform | Application hosting platform |
| Execution model | Serverless | EC2-based |
| Backend runtime | Node.js | Multiple languages |
| Database | Integrated PostgreSQL | Separately configured |
| Authentication | Integrated | Separately configured |
| Data API | Generated automatically | Custom implementation |
| Infrastructure control | Limited | Greater |
| Deployment previews | Built-in | Separately configured |
| Pricing | Integrated plan and applicable usage charges | Underlying AWS resources |

## Benefits

- Reduced infrastructure configuration.
- Faster development and deployment.
- Integrated database, authentication and hosting.
- Particularly suitable for AI-assisted application development.
- Lower operational complexity.

## Limitations

- Restricted standalone backend framework selection.
- Less infrastructure control than ECS or Elastic Beanstalk.
- Greater dependency on the Amplify platform.
- Custom long-running processes and background workers require separately deployed services.
- Managed backend lifecycle is tied to the Amplify application.

## Solution Architect decision guide

| Business requirement | Solution |
| --- | --- |
| Rapid full-stack web application development | Amplify Gen 3 |
| Existing .NET or Python application | Elastic Beanstalk |
| Containerized microservices | ECS + Fargate |
| Event-driven processing | Lambda |
| AI agent execution | AgentCore Runtime |

**Key distinction:** Amplify Gen 3 manages an integrated web application stack rather than just its execution environment.

## References

- [Amplify Gen 3 launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/)
- [Amplify Gen 3 documentation](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [Supported frameworks](https://docs.aws.amazon.com/amplify/latest/userguide/frameworks.html)
- [SSR runtime and supported features](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-supported-features.html)
- [Amplify backend](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html)
- [Server-side logic](https://docs.aws.amazon.com/amplify/latest/userguide/backend-server-logic.html)

[Back to Chapter 3 — Compute and hosting](03-compute-and-hosting.md)
