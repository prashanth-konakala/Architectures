# AWS Multi-Region Architecture — ECS

Active-active or active-passive ECS/Fargate across two AWS regions for regional resilience.

## Diagram

```mermaid
flowchart LR
    User[Users / Clients] --> R53[Route 53 latency / failover routing + health checks]
    R53 --> GA[AWS Global Accelerator]
    GA --> ALB1[ALB Region A]
    GA --> ALB2[ALB Region B]
    subgraph RA[Region A — primary]
        ALB1 --> ECS1[ECS services A — Fargate]
        ECS1 --> DB1[(Aurora Global Database — writer)]
        ECS1 --> CACHE1[(ElastiCache A)]
        ECR1[ECR A] --> ECS1
    end
    subgraph RB[Region B — secondary]
        ALB2 --> ECS2[ECS services B — Fargate]
        ECS2 --> DB2[(Aurora Global Database — reader)]
        ECS2 --> CACHE2[(ElastiCache B)]
        ECR2[ECR B replicated] --> ECS2
    end
    DB1 -->|async replication| DB2
    S3[S3 Cross-Region Replication] --> RA
    S3 --> RB
    CICD[CI/CD pipeline] -->|deploy region by region| ECS1
    CICD -->|deploy region by region| ECS2
    ECS1 --> OBS[Central observability]
    ECS2 --> OBS
```

## Components

- Identical ECS clusters, services, task definitions and VPCs per region from shared infrastructure-as-code modules.
- Route 53 health checks / Global Accelerator for steering; Aurora Global Database or DynamoDB Global Tables; S3 and ECR replication.

## Traffic and deployment flow

Users reach the nearest healthy region. Deployments roll through one region, pass health and synthetic checks, then proceed to the next, with circuit-breaker rollback per service.

## High availability and disaster recovery

State RTO/RPO. Active-passive keeps secondary tasks at a warm minimum and scales up on failover; active-active needs write-conflict handling. Practise regional evacuation.

## Observability

Global and per-region dashboards, replication-lag alerts, external synthetic checks and SLO burn-rate alerts.

## Security

Same task IAM roles, security groups, WAF and secrets handling in both regions; per-region encryption keys.

## Scaling

Service auto scaling per region; keep enough headroom (or rapid scale-up) in the secondary region for full traffic, proven by load and capacity testing.

## Trade-offs

Simpler operations than multi-region Kubernetes, but still double the platform/data cost and data-consistency work. Choose it for AWS-native workloads needing regional resilience.
