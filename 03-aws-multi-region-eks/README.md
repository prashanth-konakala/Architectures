# AWS Multi-Region Architecture — EKS

Active-active or active-passive EKS across two AWS regions for regional resilience and lower latency.

## Diagram

```mermaid
flowchart LR
    User[Users / Clients] --> R53[Route 53 latency / failover routing + health checks]
    R53 -->|primary| GA[AWS Global Accelerator]
    GA --> ALB1[ALB Region A]
    GA --> ALB2[ALB Region B]
    subgraph RA[Region A — primary]
        ALB1 --> EKS1[EKS cluster A]
        EKS1 --> DB1[(Aurora Global Database — writer)]
        EKS1 --> CACHE1[(ElastiCache A)]
        ECR1[ECR A] --> EKS1
    end
    subgraph RB[Region B — secondary]
        ALB2 --> EKS2[EKS cluster B]
        EKS2 --> DB2[(Aurora Global Database — reader)]
        EKS2 --> CACHE2[(ElastiCache B)]
        ECR2[ECR B replicated] --> EKS2
    end
    DB1 -->|async replication| DB2
    S3[S3 Cross-Region Replication] --> RA
    S3 --> RB
    GIT[GitOps repo] -->|same manifests| EKS1
    GIT -->|same manifests| EKS2
    EKS1 --> OBS[Central observability]
    EKS2 --> OBS
```

## Components

- Identical EKS clusters, VPCs and add-ons per region, built from the same infrastructure-as-code modules.
- Route 53 health checks and Global Accelerator for traffic steering.
- Aurora Global Database, DynamoDB Global Tables or similar for data replication; S3 Cross-Region Replication for objects; ECR replication for images.

## Traffic and deployment flow

Users are routed to the nearest healthy region. Deploy to the secondary region first, verify, then promote to primary — or deploy region-by-region with automated checks between stages. Configuration differences are limited to region-specific values.

## High availability and disaster recovery

Define RTO/RPO explicitly. Active-passive is cheaper with a tested failover runbook; active-active removes failover time but needs conflict handling for writes. Run game days that evacuate a region.

## Observability

Per-region dashboards plus a global view; synthetic checks from outside AWS; alerts on replication lag and health-check status.

## Security

Consistent IAM/IRSA, network policies and WAF rules in both regions; secrets replicated securely; encryption keys per region.

## Scaling

Each region scales independently (HPA + Karpenter/Cluster Autoscaler). Keep headroom in the secondary region to absorb full traffic, validated by load and capacity testing.

## Trade-offs

Multi-region roughly doubles platform and data costs and adds data-consistency complexity. It is justified when regional failure or latency requirements demand it.
