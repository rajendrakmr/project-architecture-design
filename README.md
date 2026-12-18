# AWS Highly Available Three-Tier & Microservices Architecture Playbook

A hands-on learning project for designing, deploying, scaling, securing, and operating highly available applications on AWS using multiple architecture approaches.

> **Project goal:** Build one application and deploy it using different AWS architectures so you can explain the trade-offs in DevOps, Cloud, SRE, and Platform Engineering interviews.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Application to Build](#2-application-to-build)
3. [Core Architecture Principles](#3-core-architecture-principles)
4. [Common AWS Network Design](#4-common-aws-network-design)
5. [Approach 1 — Traditional EC2](#5-approach-1--traditional-ec2)
6. [Approach 2 — Container-Based ECS Fargate](#6-approach-2--container-based-ecs-fargate)
7. [Approach 3 — Kubernetes with EKS](#7-approach-3--kubernetes-with-eks)
8. [Approach 4 — Serverless](#8-approach-4--serverless)
9. [Approach 5 — Hybrid EC2 + ECS](#9-approach-5--hybrid-ec2--ecs)
10. [Approach 6 — Performance-Focused](#10-approach-6--performance-focused)
11. [Approach 7 — Microservices on ECS](#11-approach-7--microservices-on-ecs)
12. [Approach 8 — Microservices on EKS](#12-approach-8--microservices-on-eks)
13. [Architecture Comparison](#13-architecture-comparison)
14. [High Availability Checklist](#14-high-availability-checklist)
15. [Security Checklist](#15-security-checklist)
16. [CI/CD and GitOps](#16-cicd-and-gitops)
17. [Monitoring and Observability](#17-monitoring-and-observability)
18. [Failure and Recovery Exercises](#18-failure-and-recovery-exercises)
19. [Suggested Implementation Roadmap](#19-suggested-implementation-roadmap)
20. [Interview Questions](#20-interview-questions)
21. [Cost and Cleanup Notes](#21-cost-and-cleanup-notes)
22. [Important Design Notes](#22-important-design-notes)

---

## 1. Project Overview

You will implement the same business application using these deployment patterns:

| # | Approach | Frontend | Backend / Compute | Data layer |
|---|---|---|---|---|
| 1 | Traditional | EC2 + Nginx (or S3 + CloudFront) | EC2 Auto Scaling | RDS Multi-AZ |
| 2 | Container-based | S3 + CloudFront | ECS Fargate + ALB | RDS Multi-AZ |
| 3 | Kubernetes | S3 + CloudFront | EKS + ALB | RDS Multi-AZ |
| 4 | Serverless | S3 + CloudFront | API Gateway + Lambda | DynamoDB |
| 5 | Hybrid | EC2 Auto Scaling + ALB | ECS Fargate + ALB | RDS Multi-AZ |
| 6 | Performance-focused | S3 + CloudFront | EC2 Auto Scaling + ALB | ElastiCache Redis + RDS |
| 7 | Microservices on ECS | S3 + CloudFront | Multiple ECS services | RDS/Aurora, Redis, SQS |
| 8 | Microservices on EKS | S3 + CloudFront | Multiple Kubernetes Deployments | RDS/Aurora, Redis, SQS |

These are patterns, not an exhaustive list or a fixed industry standard. A design is highly available only when its components, configuration, capacity, dependencies, and recovery processes support the required availability target.

### Recommended starting point

For a typical new AWS application, start with **S3 + CloudFront + ECS Fargate + ALB + RDS Multi-AZ**. It offers a practical balance of availability, scalability, and operational simplicity.

Choose EKS when Kubernetes capabilities, portability, platform standards, or existing team expertise justify its additional operational complexity.

---

## 2. Application to Build

Build a small **Task Manager / Todo application** first. Reuse the same business functionality across the deployment approaches.

### Functional requirements

- Create a task.
- List all tasks.
- View one task.
- Update a task title.
- Mark a task completed or pending.
- Delete a task.
- Expose a health endpoint.
- Validate request data and return useful HTTP status codes.

### Suggested technology stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite |
| Backend | Node.js + Express |
| Relational database | MySQL |
| Containerization | Docker |
| Source control | GitHub |
| CI/CD | GitHub Actions; Jenkins can be an alternative |
| Infrastructure as Code | Terraform |
| Container registry | Amazon ECR |
| Monitoring | CloudWatch; Prometheus + Grafana for Kubernetes |
| Secrets | AWS Secrets Manager |

### Suggested API contract

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Backend health check |
| GET | `/api/tasks` | List tasks |
| GET | `/api/tasks/:id` | Get a task |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/:id` | Update a task |
| PATCH | `/api/tasks/:id/complete` | Change completion status |
| DELETE | `/api/tasks/:id` | Delete a task |

Example task:

```json
{
  "id": 1,
  "title": "Learn AWS ECS",
  "completed": false
}
```

### Suggested repository layout

```text
aws-ha-architecture-lab/
├── frontend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
├── backend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
├── database/
│   └── init.sql
├── infrastructure/
│   └── terraform/
│       ├── modules/
│       └── environments/
├── deployments/
│   ├── ec2/
│   ├── ecs/
│   ├── eks/
│   └── serverless/
├── .github/
│   └── workflows/
└── README.md
```

Keep application configuration outside the source code. Use environment variables or a configuration service, and never commit passwords, access keys, or production secrets.

---

## 3. Core Architecture Principles

### What is a three-tier application?

A three-tier application separates responsibilities into three logical layers:

1. **Presentation tier:** User interface, for example React.
2. **Application tier:** Business logic and APIs, for example Node.js.
3. **Data tier:** Persistent data, for example MySQL or DynamoDB.

A tier is a logical responsibility, not necessarily a separate EC2 instance, container, subnet, or AWS service. For example, frontend and backend can run on the same EC2 instance in a small deployment, although separate deployment units are usually easier to scale and secure.

### Multi-AZ vs High Availability vs Multi-Region

- **Multi-AZ:** Deploys resources across multiple Availability Zones in one AWS Region.
- **High Availability (HA):** The application continues to provide its required service during defined component failures.
- **Multi-Region DR:** Provides recovery capability if an entire AWS Region becomes unavailable.

Multi-AZ is a common HA building block, but it does not automatically guarantee HA. You also need health checks, traffic routing, sufficient surviving capacity, resilient dependencies, backups, and tested recovery procedures.

### Availability design questions

Before choosing services, establish:

- Required uptime / availability target.
- Recovery Time Objective (RTO): how quickly service must recover.
- Recovery Point Objective (RPO): how much data loss is acceptable.
- Expected normal and peak traffic.
- Whether the workload is stateful or stateless.
- Database consistency and transaction requirements.
- Compliance, security, and data residency requirements.
- Budget and operational skills of the team.

---

## 4. Common AWS Network Design

Use a VPC with private application and database subnets distributed across at least two AZs.

Example CIDR plan (illustrative):

| Subnet | AZ-A | AZ-B |
|---|---|---|
| Public | `10.0.1.0/24` | `10.0.2.0/24` |
| Private application | `10.0.11.0/24` | `10.0.12.0/24` |
| Private database | `10.0.21.0/24` | `10.0.22.0/24` |

Example network flow:

```text
                         Internet
                            |
                     Internet Gateway
                            |
               +------------+------------+
               |                         |
          Public AZ-A               Public AZ-B
          ALB subnet                ALB subnet
          NAT Gateway               NAT Gateway
               |                         |
        Private App AZ-A          Private App AZ-B
        EC2 / ECS / EKS           EC2 / ECS / EKS
               |                         |
               +------------+------------+
                            |
                    Private DB subnets
                       RDS Multi-AZ
```

### Route table principles

- Public subnet default route: `0.0.0.0/0` to the Internet Gateway.
- Private application subnet default route: normally to a NAT Gateway in the same AZ when independent AZ egress is required.
- Database subnets: no direct route to the internet.
- Consider VPC endpoints for AWS services such as S3, ECR, CloudWatch, and Secrets Manager where appropriate.

### Security group flow

| Security group | Inbound rule |
|---|---|
| ALB SG | HTTPS 443 from approved internet ranges or CloudFront origin access path |
| Backend SG | Application port (for example 8080) only from ALB SG |
| Database SG | MySQL 3306 only from backend SG |
| Cache SG | Redis port 6379 only from authorized application SG |

Do not expose database or cache ports publicly. For CloudFront-to-ALB traffic, restrict the origin path using an appropriate origin access control pattern, such as a secret custom header plus restrictive network controls, or another supported private-origin design.

### NAT Gateway availability and cost

For stronger AZ fault isolation, use one NAT Gateway per AZ and route each AZ's private subnets through the NAT Gateway in that AZ. This adds cost. A shared NAT Gateway is cheaper but creates an AZ dependency and potential cross-AZ data charges.

---

## 5. Approach 1 — Traditional EC2

### Architecture

```text
Users
  |
Route 53
  |
ALB (public subnets, AZ-A and AZ-B)
  |
  +--------------------------+
  |                          |
AZ-A                       AZ-B
EC2 frontend / Nginx       EC2 frontend / Nginx
EC2 backend                EC2 backend
  |                          |
  +------------+-------------+
               |
         RDS Multi-AZ
```

For a clean three-tier separation, use separate Auto Scaling Groups and target groups for frontend and backend, or serve the frontend from S3 + CloudFront and keep EC2 for the backend. Avoid exposing the backend directly to the internet.

### AWS components

- VPC and public/private subnets across two AZs.
- Application Load Balancer.
- Frontend EC2 Auto Scaling Group (if hosting frontend on EC2).
- Backend EC2 Auto Scaling Group.
- Launch Template and EC2 IAM instance profile.
- RDS MySQL Multi-AZ DB instance deployment.
- Secrets Manager and CloudWatch.

### Implementation steps

1. Create VPC, subnets, route tables, Internet Gateway, and NAT Gateways.
2. Create security groups for ALB, frontend, backend, and RDS.
3. Create an EC2 Launch Template for the backend.
4. Install the application using user data, or use a configuration-management/deployment process.
5. Create an Auto Scaling Group spanning private subnets in two AZs.
6. Create an ALB target group and health check using `/health`.
7. Attach the ASG to the target group.
8. Create an RDS Multi-AZ deployment in private DB subnets.
9. Store DB credentials in Secrets Manager.
10. Configure CloudWatch alarms for CPU, status checks, ALB 5xx, target health, and application metrics.
11. Configure rolling/instance refresh deployment and test rollback.

### HA considerations

- Minimum two healthy backend instances across AZs.
- ALB health checks remove unhealthy targets from routing.
- ASG replaces failed instances.
- RDS Multi-AZ provides standby-based failover.
- Ensure the surviving AZ has enough capacity during an AZ outage.

### Best suited for

- Legacy applications.
- Applications needing OS-level control.
- Teams with strong EC2 administration experience.
- Workloads not yet containerized.

---

## 6. Approach 2 — Container-Based ECS Fargate

### Architecture

```text
Users
  |
Route 53
  |
CloudFront
  |
S3 (React frontend)

Browser API request
  |
ALB (public subnets, AZ-A and AZ-B)
  |
  +--------------------------+
  |                          |
AZ-A                       AZ-B
ECS Fargate task           ECS Fargate task
(private subnet)           (private subnet)
  |                          |
  +------------+-------------+
               |
         RDS Multi-AZ
```

### AWS components

- S3 bucket for frontend build files.
- CloudFront distribution.
- ECR repository for backend image.
- ECS cluster and Fargate service.
- ALB and target group using IP target type.
- ECS task definition and task execution/task IAM roles.
- RDS Multi-AZ.
- Secrets Manager and CloudWatch Logs.

### Implementation steps

1. Build and test the React frontend and Node.js API.
2. Create Dockerfiles and build the backend image.
3. Create an ECR repository and push a versioned image.
4. Upload the frontend build to S3 and configure CloudFront.
5. Create an ECS cluster.
6. Create a task definition with CPU, memory, container port, logging, and secret references.
7. Create private-subnet Fargate tasks across at least two AZs.
8. Create an ALB, target group, listener, and `/health` health check.
9. Create an ECS service with desired count of at least two and attach it to the target group.
10. Configure ECS Service Auto Scaling based on CPU, memory, or request metrics.
11. Create RDS Multi-AZ and configure connectivity from the ECS task security group.
12. Configure deployment circuit breaker and rollback.
13. Configure CloudWatch alarms and logs.

### HA considerations

- Run at least two tasks and distribute them across AZs.
- Use ALB health checks and ECS task replacement.
- Configure deployment minimum/maximum healthy percentages appropriately.
- Ensure subnets have enough IP addresses and tasks have enough capacity.
- RDS Multi-AZ supports database failover; the application must reconnect safely.

### Best suited for

- Most new containerized applications.
- Teams wanting managed containers without managing Kubernetes worker nodes.
- Microservices with moderate orchestration needs.

---

## 7. Approach 3 — Kubernetes with EKS

### Architecture

```text
Users
  |
CloudFront
  |
S3 (React frontend)

API request
  |
ALB / AWS Load Balancer Controller
  |
EKS cluster
  |
  +--------------------------+
  |                          |
AZ-A                       AZ-B
Worker nodes               Worker nodes
  |                          |
API pods                   API pods
  |                          |
  +------------+-------------+
               |
         RDS Multi-AZ
```

The EKS control plane is AWS managed and distributed across multiple AZs. Your worker capacity and workloads still need deliberate multi-AZ design.

### AWS components

- EKS cluster.
- Managed node groups or another supported compute option.
- ECR.
- AWS Load Balancer Controller.
- Kubernetes Deployments, Services, Ingress, ConfigMaps, and Secrets integration.
- HPA and Karpenter or Cluster Autoscaler.
- Pod Disruption Budgets and topology spread constraints.
- RDS Multi-AZ.
- Secrets Manager with External Secrets Operator or Secrets Store CSI Driver.

### Example Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-api
  namespace: todo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: todo-api
  template:
    metadata:
      labels:
        app: todo-api
    spec:
      containers:
        - name: todo-api
          image: ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/todo-api:v1
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

### Example topology spread constraint

Add this under `spec.template.spec` to encourage replicas to spread across AZs:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: todo-api
```

`DoNotSchedule` gives a stronger distribution requirement but can leave pods Pending if eligible nodes/capacity are unavailable. Plan node capacity and AZ placement accordingly.

### Example Pod Disruption Budget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: todo-api-pdb
  namespace: todo
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: todo-api
```

A PDB protects against certain voluntary disruptions; it does not prevent involuntary failures such as an AZ outage.

### Implementation steps

1. Create EKS cluster and node groups spanning at least two AZs.
2. Create ECR repositories and push images.
3. Install AWS Load Balancer Controller with an appropriately scoped IAM role.
4. Deploy the application using Deployment and Service resources.
5. Configure Ingress to provision an ALB.
6. Add readiness/liveness probes, resource requests/limits, and replica counts.
7. Add topology spread constraints and PDBs.
8. Configure HPA and node autoscaling.
9. Integrate Secrets Manager securely.
10. Configure Argo CD for GitOps if desired.
11. Connect to RDS using private networking and least-privilege security groups.
12. Monitor cluster, node, pod, and application health.

### Best suited for

- Organizations already standardized on Kubernetes.
- Complex microservices platforms.
- Teams needing Kubernetes ecosystem tools and scheduling controls.
- Platform engineering environments.

---

## 8. Approach 4 — Serverless

### Architecture

```text
Users
  |
CloudFront
  |
S3 (React frontend)
  |
API Gateway
  |
Lambda functions
  |
DynamoDB
```

### AWS components

- S3 and CloudFront.
- API Gateway.
- Lambda functions for API operations.
- DynamoDB table.
- IAM execution roles.
- CloudWatch Logs and alarms.
- Optional SQS/EventBridge for asynchronous work.

### Implementation steps

1. Build the React frontend and upload its static build to S3.
2. Configure CloudFront.
3. Create DynamoDB table with a suitable partition/sort key design.
4. Create Lambda functions for create, read, update, and delete operations.
5. Configure API Gateway routes and integrations.
6. Give each function only the IAM permissions it needs.
7. Configure validation, throttling, logging, alarms, and concurrency controls.
8. Add SQS or EventBridge for asynchronous processing if required.
9. Configure backup/point-in-time recovery according to data requirements.

### HA considerations

- API Gateway and Lambda are managed regional services designed for availability across AZs; you do not deploy one Lambda per AZ.
- DynamoDB is a managed multi-AZ service.
- Set concurrency limits and consider downstream throttling.
- Design retries and idempotency for events.
- For regional disaster recovery, design a separate multi-Region strategy.

### Best suited for

- Event-driven workloads.
- APIs with variable or bursty traffic.
- Small services with limited infrastructure operations.
- Workloads compatible with serverless execution and data models.

---

## 9. Approach 5 — Hybrid EC2 + ECS

### Architecture

```text
Users
  |
Route 53
  |
ALB
  |
EC2 frontend Auto Scaling Group
  |
Backend API routing / internal ALB
  |
ECS Fargate service across AZs
  |
RDS Multi-AZ
```

An alternative is to host the frontend on S3 + CloudFront and keep only selected legacy components on EC2.

### Why use hybrid?

- The frontend or a legacy component requires EC2.
- The backend is being modernized into containers.
- Migration must happen incrementally.
- Different workloads have different runtime or operating-system requirements.

### Implementation steps

1. Deploy the existing frontend on EC2 in an Auto Scaling Group.
2. Put the frontend behind an ALB.
3. Containerize the backend and push its image to ECR.
4. Deploy backend tasks using ECS Fargate across two AZs.
5. Route frontend API calls to an internal or public-facing ALB as appropriate.
6. Connect ECS tasks to RDS Multi-AZ.
7. Secure communication with security groups and TLS.
8. Monitor both EC2 and ECS components.

### HA considerations

Each tier must have its own redundancy. A highly available ECS backend does not compensate for a single frontend EC2 instance.

### Best suited for

- Gradual modernization.
- Legacy applications.
- Mixed workloads.
- Organizations migrating without a complete rewrite.

---

## 10. Approach 6 — Performance-Focused

### Architecture

```text
Users
  |
CloudFront
  |
S3 (React frontend)

API request
  |
ALB
  |
EC2 Auto Scaling Group across AZs
  |
  +----------------------+
  |                      |
ElastiCache Redis      RDS Multi-AZ
(cache)                (source of truth)
```

### AWS components

- S3 + CloudFront.
- ALB.
- EC2 Auto Scaling Group.
- ElastiCache for Redis.
- RDS Multi-AZ.
- CloudWatch metrics and alarms.

### Cache-aside flow

1. Application receives a request.
2. Application checks Redis for the requested data.
3. If found, return the cached value.
4. If not found, query RDS.
5. Store the result in Redis with an appropriate TTL.
6. Return the result.

### HA and consistency considerations

- Use an ElastiCache deployment mode/topology that supports replication and Multi-AZ automatic failover for the chosen Redis-compatible engine and requirements.
- Redis is normally a cache, not the source of truth.
- Define TTLs and invalidation rules.
- Handle cache misses and Redis unavailability gracefully by falling back to the database where safe.
- Protect RDS from cache stampedes and sudden load increases.
- RDS Multi-AZ provides database availability; read replicas or suitable database scaling patterns address read scaling.

### Best suited for

- Read-heavy applications.
- Frequently requested data.
- Workloads where measured cache benefit justifies cost and complexity.

Do not add Redis by default. Benchmark first and introduce caching where it solves a measured bottleneck.

---

## 11. Approach 7 — Microservices on ECS

### Example services

Break the application into independently deployable services:

| Service | Responsibility | Example data ownership |
|---|---|---|
| User Service | Registration and profile | User data |
| Product Service | Product catalogue | Product data |
| Order Service | Order creation and status | Order data |
| Payment Service | Payment workflow | Payment references/status |
| Notification Service | Email/SMS notifications | Delivery status, if needed |

For a learning lab, these can initially share one database server with separate schemas. In production, services should own their data and avoid tightly coupled shared-table access. Separate databases or schemas are design choices based on isolation, consistency, and operational needs.

### Architecture

```text
                         Users
                           |
                    CloudFront + S3
                       Frontend
                           |
                    API Gateway / ALB
                           |
              +------------+------------+
              |            |            |
          User ECS     Product ECS    Order ECS
           Service       Service       Service
              |            |            |
              +------------+------------+
                           |
                    Internal ALB /
                    Service Discovery
                           |
                  Payment ECS Service
                           |
                    SQS / EventBridge
                           |
                 Notification ECS Service

             Data services (private networking)
             RDS/Aurora | Redis | SQS
```

### AWS components

- S3 + CloudFront for frontend.
- ECS cluster with one ECS service per microservice.
- ECR repository per service or a governed repository strategy.
- ALB for external HTTP routing; internal ALB or AWS Cloud Map for service discovery where appropriate.
- SQS/EventBridge for asynchronous communication.
- RDS/Aurora and/or DynamoDB according to service data needs.
- ElastiCache only where caching is justified.
- Secrets Manager.
- CloudWatch logs, metrics, and alarms.

### HA considerations

- Run multiple tasks per critical service across AZs.
- Configure health checks and service auto scaling.
- Use queues to decouple asynchronous work.
- Make consumers idempotent because messages can be delivered more than once.
- Apply timeouts, bounded retries, and circuit-breaker patterns.
- Avoid synchronous dependency chains where possible.
- Make each service resilient to downstream failures.

### Best suited for

- Teams adopting microservices without Kubernetes.
- Independently deployable services.
- Organizations wanting managed container orchestration.

---

## 12. Approach 8 — Microservices on EKS

### Architecture

```text
                         Users
                           |
                    CloudFront + S3
                       Frontend
                           |
                    API Gateway / ALB
                           |
                AWS Load Balancer Controller
                           |
                      EKS Cluster
          +----------------+----------------+
          |                                 |
         AZ-A                              AZ-B
     Worker nodes                      Worker nodes
          |                                 |
   +------+------+                   +------+------+
   |      |      |                   |      |      |
 User  Product  Order               User  Product  Order
 Pods   Pods    Pods                Pods   Pods    Pods
          |                                 |
          +----------------+----------------+
                           |
                 Internal Kubernetes Services
                           |
             Payment / Notification workloads
                           |
                    SQS / EventBridge
                           |
                RDS/Aurora / Redis / DynamoDB
```

This is a conceptual view. Use independent Deployments and Services for each microservice. Do not assume that every service needs its own ALB; an Ingress or Gateway can route multiple paths/hosts to internal Kubernetes Services.

### Kubernetes resources per service

- Deployment.
- ClusterIP Service.
- ConfigMap for non-sensitive configuration.
- External Secrets Operator or Secrets Store CSI Driver for secret integration.
- HPA.
- PDB.
- Readiness and liveness probes.
- Resource requests and limits.
- Topology spread constraints or pod anti-affinity.
- NetworkPolicy where the CNI supports it.

### Example service layout

```text
namespace: ecommerce
├── user-service
│   ├── Deployment
│   └── ClusterIP Service
├── product-service
│   ├── Deployment
│   └── ClusterIP Service
├── order-service
│   ├── Deployment
│   └── ClusterIP Service
├── payment-service
│   ├── Deployment
│   └── ClusterIP Service
└── notification-service
    ├── Deployment
    └── ClusterIP Service
```

### HA considerations

- Spread worker nodes across AZs.
- Run multiple replicas of critical services.
- Use topology spread constraints and PDBs.
- Configure HPA for pods and Karpenter/Cluster Autoscaler for nodes.
- Ensure the cluster can schedule workloads after losing an AZ.
- Use readiness probes so unready pods do not receive traffic.
- Use Argo CD for GitOps if desired.
- Use RDS Multi-AZ or an appropriate managed data service.
- Test service-to-service failure behavior and queue retry/dead-letter handling.

### Best suited for

- Large microservices platforms.
- Kubernetes-standardized organizations.
- Advanced scheduling, extensibility, and platform engineering.
- Teams with the skills to operate and upgrade Kubernetes reliably.

---

## 13. Architecture Comparison

| Approach | Operational effort | Flexibility | Typical fit | Default recommendation |
|---|---:|---:|---|---|
| Traditional EC2 | Medium–High | High OS control | Legacy / special OS needs | When EC2 control is needed |
| ECS Fargate | Low–Medium | Good | Most containerized applications | **Best general starting point** |
| EKS | High | Very high | Kubernetes platforms / complex microservices | When Kubernetes is justified |
| Serverless | Low infrastructure management; application design still matters | Service-specific | Event-driven / variable workloads | When workload fits serverless |
| Hybrid | Medium–High | High | Incremental modernization | Transitional or mixed workloads |
| Performance-focused | Medium–High | High | Measured read-heavy bottlenecks | Add cache only when needed |
| Microservices on ECS | Medium | Good | Independently deployed services | Good managed-container option |
| Microservices on EKS | High | Very high | Large Kubernetes microservices platform | For Kubernetes-skilled teams |

The number of microservices alone should not decide ECS vs EKS. Consider team skills, deployment needs, platform standards, operational maturity, workload behavior, and total cost.

---

## 14. High Availability Checklist

Use this checklist for every architecture.

### Network and entry layer

- [ ] VPC spans at least two AZs.
- [ ] Public and private subnets are separated.
- [ ] Load balancer is enabled in multiple AZs where applicable.
- [ ] Security groups allow only required traffic.
- [ ] DNS and TLS certificates are configured.
- [ ] NAT Gateway design and AZ failure behavior are understood.
- [ ] VPC endpoints are considered for private AWS service access.

### Compute layer

- [ ] At least two instances/tasks/pods for critical stateless services.
- [ ] Workloads are distributed across AZs.
- [ ] Health checks and readiness checks are configured.
- [ ] Auto scaling has sensible minimum, maximum, and desired capacity.
- [ ] Surviving AZs have enough capacity for the required failure scenario.
- [ ] Deployment strategy supports rollback.
- [ ] Application is stateless or session state is stored in a shared durable service.

### Database and data layer

- [ ] RDS Multi-AZ or another suitable HA data design is configured.
- [ ] Automated backups and retention are configured.
- [ ] Restore procedures are tested.
- [ ] Connection retry and failover handling are implemented.
- [ ] Database is private and only reachable from authorized application security groups.
- [ ] Read replicas are not confused with Multi-AZ standby: they serve different purposes.
- [ ] RPO/RTO requirements are documented.

### Operations

- [ ] CloudWatch logs, metrics, dashboards, and alarms are configured.
- [ ] On-call alerting and runbooks exist.
- [ ] Deployment and rollback are tested.
- [ ] Failure exercises are performed.
- [ ] Capacity and quota limits are reviewed.
- [ ] Disaster recovery strategy is documented.

---

## 15. Security Checklist

- [ ] Use IAM roles for EC2, ECS tasks, EKS workloads, and Lambda instead of long-lived access keys.
- [ ] Apply least privilege to every IAM role and policy.
- [ ] Use permission boundaries where the organization needs guardrails for delegated IAM administration.
- [ ] Store passwords and API tokens in Secrets Manager or another approved secret store.
- [ ] Rotate secrets where supported and test application reconnection after rotation.
- [ ] Encrypt data at rest using AWS KMS where appropriate.
- [ ] Enforce HTTPS/TLS for client and service communication.
- [ ] Keep databases and caches in private subnets.
- [ ] Patch base images and operating systems.
- [ ] Scan container images and dependencies.
- [ ] Enable CloudTrail and appropriate security monitoring.
- [ ] Avoid secrets in Git, Docker images, Terraform state, logs, or CI output.
- [ ] Restrict administrative access and use MFA/SSO.

---

## 16. CI/CD and GitOps

### Suggested pipeline

```text
Developer Push
      |
GitHub Repository
      |
GitHub Actions
      |
+-----+-------------------------------+
|                                     |
Frontend pipeline                  Backend pipeline
|                                     |
Install dependencies                Install dependencies
Run tests                           Run tests
Build React                         Build Docker image
Upload to S3                        Scan image
Invalidate CloudFront               Push image to ECR
                                      |
                               Deploy ECS / EKS
                                      |
                              Health-check validation
                                      |
                               Rollback if needed
```

### Pipeline stages

1. Checkout source.
2. Install dependencies.
3. Run linting and unit tests.
4. Run dependency and secret scans.
5. Build frontend or container image.
6. Scan image for vulnerabilities.
7. Publish versioned artifacts to S3/ECR.
8. Deploy to the target environment.
9. Run smoke tests and health checks.
10. Roll back if deployment health checks fail.

### Deployment options

| Platform | Deployment approach |
|---|---|
| EC2 | CodeDeploy, ASG instance refresh, or controlled deployment automation |
| ECS | Rolling deployment; blue/green with supported deployment tooling |
| EKS | Rolling update; Argo CD GitOps; progressive delivery tooling if required |
| Lambda | Versioned functions and aliases with gradual traffic shifting |
| Frontend | Versioned S3 artifacts and CloudFront invalidation |

Use separate AWS accounts/environments for dev, staging, and production where practical. Protect production deployments with approvals and limited deployment roles.

---

## 17. Monitoring and Observability

### Metrics to monitor

| Layer | Useful metrics |
|---|---|
| ALB | Request count, target response time, HTTP 4xx/5xx, unhealthy targets |
| EC2 | CPU, memory (via agent), disk, status checks |
| ECS | CPU/memory utilization, running/pending tasks, deployment failures |
| EKS | Node health, pod restarts, Pending pods, CPU/memory, API errors |
| RDS | CPU, connections, storage, latency, failover events |
| Redis | Memory, evictions, cache hit ratio, replication health |
| Lambda | Errors, duration, throttles, concurrent executions |
| Application | Request rate, error rate, latency, queue depth |

### Observability pillars

- **Metrics:** How the system is performing.
- **Logs:** What happened in the system.
- **Traces:** Where time is spent across service boundaries.

For microservices, use correlation/request IDs and distributed tracing so a request can be followed across services.

---

## 18. Failure and Recovery Exercises

Do not only deploy the architecture. Prove how it behaves when components fail.

| Test | Expected behavior |
|---|---|
| Stop one EC2 instance | ALB stops routing to it; ASG replaces it |
| Stop one ECS task | ALB removes unhealthy target; ECS starts replacement |
| Delete one Kubernetes pod | Deployment controller creates replacement pod |
| Drain one EKS node | Pods are rescheduled if capacity and disruption policy allow |
| Simulate an AZ loss in a controlled test environment | Service continues from surviving AZ if capacity and dependencies are sufficient |
| Trigger RDS failover in a non-production environment | Application reconnects to the new primary |
| Increase request volume | Compute scales within configured limits |
| Make Redis unavailable | Application follows its defined cache-fallback behavior |
| Make a downstream microservice slow | Timeouts/circuit breakers prevent cascading failure |
| Stop a queue consumer | Messages remain queued and are processed when consumers recover |
| Deploy a bad application version | Health checks and deployment strategy prevent or roll back the release |
| Restore a database backup | Data is recovered within tested RTO/RPO |

**Safety:** Perform failure injection only in a lab or approved non-production environment. Do not terminate production resources to test resilience without a reviewed game plan.

---

## 19. Suggested Implementation Roadmap

A practical sequence is to build the same application incrementally.

| Phase | Work | Main learning |
|---|---|---|
| 0 | Build React + Node.js + MySQL app locally | Application fundamentals |
| 1 | Dockerize frontend/backend and use Docker Compose | Containers |
| 2 | Deploy backend on EC2 with ALB, ASG, and RDS Multi-AZ | Traditional AWS HA |
| 3 | Deploy frontend to S3 + CloudFront and backend to ECS Fargate | Managed containers |
| 4 | Deploy backend to EKS with multi-AZ nodes and replicas | Kubernetes HA |
| 5 | Rebuild API using API Gateway + Lambda + DynamoDB | Serverless |
| 6 | Deploy hybrid EC2 frontend + ECS backend | Modernization patterns |
| 7 | Add Redis after measuring a read bottleneck | Caching and performance |
| 8 | Split application into services and deploy to ECS | Microservices |
| 9 | Deploy the microservices to EKS and add GitOps | Kubernetes platform engineering |
| 10 | Run failure tests, document RTO/RPO, and optimize cost | SRE and production readiness |

### Deliverables for each phase

- Architecture diagram.
- Terraform code.
- Application and Docker configuration.
- CI/CD workflow.
- Deployment instructions.
- Security and IAM design.
- Monitoring dashboard/alarms.
- Failure-test results.
- Cost notes.
- Interview explanation.

---

## 20. Interview Questions

Be ready to explain:

1. What is a three-tier application?
2. What is the difference between Multi-AZ and Multi-Region?
3. Does Multi-AZ automatically guarantee high availability?
4. Why put application servers in private subnets?
5. Why use an ALB in front of multiple application instances?
6. What happens when an EC2 instance or ECS task becomes unhealthy?
7. How does ECS distribute tasks across AZs?
8. What is the difference between ECS and EKS?
9. When would you choose Fargate instead of EC2-backed ECS?
10. How do HPA and node autoscaling differ?
11. What do readiness and liveness probes do?
12. What does a PodDisruptionBudget protect against?
13. What is the difference between RDS Multi-AZ and a read replica?
14. How does an application handle RDS failover?
15. Why use Redis, and what happens if Redis becomes unavailable?
16. Why use SQS between microservices?
17. How do you prevent duplicate message processing?
18. How do you manage secrets in ECS and EKS?
19. How do you deploy without downtime?
20. What are RTO and RPO?
21. How would you design cross-Region disaster recovery?
22. How do you identify a bottleneck using metrics, logs, and traces?
23. How would you secure service-to-service communication?
24. How do you prevent one failing microservice from causing a cascading failure?

### Sample interview answer: preferred three-tier architecture

> For a typical new AWS three-tier application, I would use S3 and CloudFront for the React frontend, ECS Fargate for the Node.js backend, and RDS Multi-AZ for MySQL. I would place the ALB in public subnets and ECS tasks in private subnets across at least two Availability Zones. I would configure multiple tasks, health checks, service auto scaling, Secrets Manager, CloudWatch monitoring, and Terraform for repeatable infrastructure. I would also test task replacement and database failover. The final design would be validated against the business RTO, RPO, availability target, and budget.

### Sample interview answer: microservices platform

> For a microservices application, I would first assess service count, team expertise, deployment requirements, traffic patterns, and operational maturity. ECS Fargate is a strong choice when we want managed containers with lower operational overhead. I would choose EKS when Kubernetes capabilities and the platform ecosystem justify the additional complexity. In either case, I would run multiple instances of critical services across AZs, use health checks and autoscaling, decouple asynchronous workflows with SQS or EventBridge, keep service data ownership clear, and implement centralized observability and secure secret management.

---

## 21. Cost and Cleanup Notes

AWS resources in this lab can incur charges, including:

- NAT Gateways and data processing.
- Application Load Balancers.
- EC2 instances and EBS volumes.
- EKS cluster and worker compute.
- ECS Fargate vCPU/memory runtime.
- RDS instances, storage, backups, and I/O.
- ElastiCache nodes.
- CloudWatch logs and metrics.
- Public IPv4 addresses and data transfer.

### Cost controls

- Use small lab-sized resources where safe and supported.
- Set AWS Budgets and billing alerts.
- Avoid leaving clusters, NAT Gateways, load balancers, RDS, and Redis running when not practicing.
- Use Terraform destroy for disposable environments, after checking state and dependencies.
- Retain required backups and artifacts before deletion.
- Do not use production data in the lab.

A highly available design costs more than a single-instance lab because it deliberately provisions redundancy. Compare cost against the business availability requirement rather than removing critical redundancy blindly.

---

## 22. Important Design Notes

1. **S3 + CloudFront:** Suitable for static frontend assets. If the frontend is server-rendered or requires a runtime server, choose an appropriate compute hosting pattern.
2. **RDS Multi-AZ:** Primarily provides database availability/failover. It is not the same as read scaling. Use read replicas or a suitable database architecture for read scaling.
3. **ECS Fargate:** Tasks should be placed in private subnets across multiple AZs. Configure desired count, placement, health checks, autoscaling, and deployment settings.
4. **EKS:** Multiple replicas alone do not guarantee AZ resilience. Nodes, pod placement, capacity, PDBs, probes, and dependencies all matter.
5. **Lambda:** Do not deploy one Lambda function per AZ. Lambda is a regional managed service.
6. **Redis:** Add it only when there is a clear caching or performance requirement. Define failure and fallback behavior.
7. **Microservices:** Avoid splitting a simple application into services solely to use Kubernetes. Microservices add network, deployment, data-consistency, and observability complexity.
8. **Multi-Region:** Add it when the business requires regional disaster recovery, and design replication, routing, failover, and data consistency explicitly.
9. **HA testing:** An architecture is not proven highly available until its failure behavior has been tested.
10. **No universal best architecture:** Choose based on business requirements, team capabilities, workload characteristics, operational maturity, and cost.

---

## Final Recommendation

For hands-on learning and interviews, implement in this order:

1. **Traditional EC2 + ALB + Auto Scaling + RDS Multi-AZ**
2. **S3 + CloudFront + ECS Fargate + ALB + RDS Multi-AZ**
3. **S3 + CloudFront + EKS + ALB + RDS Multi-AZ**
4. **API Gateway + Lambda + DynamoDB**
5. **Microservices on ECS**
6. **Microservices on EKS**

The most useful skill is not memorizing AWS service names. It is explaining **why you selected each component, how traffic flows, how the system scales, what happens during failures, how data is protected, and how the design meets its RTO/RPO and cost requirements.**
