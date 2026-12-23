# Deployment Architecture — AWS ECS

A single-region, multi-Availability-Zone deployment on Amazon ECS (Fargate) for containerised services without managing Kubernetes.

## Diagram

```mermaid
flowchart LR
    User[Users / Clients] -->|HTTPS| R53[Route 53 DNS]
    R53 --> CF[CloudFront + WAF]
    CF -->|TLS| ALB[Application Load Balancer]
    subgraph VPC[AWS VPC — 3 Availability Zones]
        subgraph Public[Public subnets]
            ALB
            NAT[NAT Gateways]
        end
        subgraph Private[Private subnets]
            subgraph ECS[Amazon ECS cluster — Fargate]
                API[API service tasks] --> SVC[Domain services]
                SVC --> WRK[Worker services]
            end
            RDS[(Aurora / RDS Multi-AZ)]
            CACHE[(ElastiCache Redis)]
            MQ[SQS / EventBridge]
        end
    end
    ALB -->|target groups| API
    SVC --> RDS
    SVC --> CACHE
    WRK --> MQ
    SVC -->|outbound via| NAT
    ECR[Amazon ECR] -->|image pull| ECS
    CICD[CI/CD pipeline] -->|new task definition revision| ECS
    ECS --> OBS[CloudWatch Logs, metrics, X-Ray / ADOT]
    SEC[Secrets Manager + task IAM roles] --> ECS
```

## Components

- **Edge:** Route 53, CloudFront, WAF and ALB with target groups per service.
- **Compute:** ECS services on Fargate; each task gets its own IAM role and security group. Service Connect or Cloud Map provides discovery.
- **Data:** Aurora/RDS Multi-AZ, ElastiCache, SQS/EventBridge.
- **Platform:** ECR, task definitions as code, Secrets Manager, ACM certificates.

## Traffic and deployment flow

Requests flow DNS → CloudFront/WAF → ALB → healthy ECS tasks. A deployment registers a new task-definition revision; ECS rolls tasks with a deployment circuit breaker and automatic rollback on failed health checks.

## High availability and disaster recovery

Run at least two tasks per service across AZs, Multi-AZ data services and automated backups. Infrastructure as code allows rebuilding in a second region; restore data from snapshots/replication.

## Observability

Container logs to CloudWatch, service-level dashboards for latency/errors/saturation, tracing with X-Ray or OpenTelemetry, and SLO-based alerts.

## Security

Private subnets, least-privilege task roles, security groups between tiers, image scanning in ECR, WAF and encryption everywhere.

## Scaling

ECS service auto scaling on CPU, memory, request count or queue depth; Fargate removes node capacity planning. Validate with load, stress and capacity testing.

## Trade-offs

ECS/Fargate is simpler and cheaper to operate than Kubernetes, with less portability and a smaller ecosystem. It suits AWS-native teams that value managed simplicity.
