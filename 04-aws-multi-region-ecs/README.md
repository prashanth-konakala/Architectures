# AWS Multi-Region Architecture with ECS

> Multi-region ECS/Fargate: identical services in two regions, global routing, replicated data tier, and infrastructure defined once in Terraform and applied per region.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v2.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart TB
    U[Users] --> GA[Global Accelerator / Route 53]
    subgraph R1[Region A]
        GA --> ALB1[ALB] --> ECS1[ECS Fargate services]
        ECS1 --> DB1[(Aurora Global primary)]
    end
    subgraph R2[Region B]
        GA --> ALB2[ALB] --> ECS2[ECS Fargate services]
        ECS2 --> DB2[(Aurora Global secondary)]
    end
    DB1 <--> DB2
    TF[Terraform modules] --> R1
    TF --> R2
    CI[CI] --> ECR1[ECR A] --> ECS1
    CI --> ECR2[ECR replication to B] --> ECS2
```

## Context — when this fits

Same availability goals as multi-region EKS, with ECS operational simplicity. Fargate removes node capacity planning in the standby region — tasks start where needed.

## Components

| Component | Role |
|---|---|
| IaC | One Terraform module, two regional instantiations; state per region |
| Images | ECR cross-region replication; deploy same digest to both |
| Traffic | Global Accelerator for fast failover without DNS TTL waits |
| Data | Aurora Global / DynamoDB global tables; S3 CRR |
| Config/secrets | Per-region Secrets Manager with replication; no hard-coded region endpoints |

## How it works

1. Deploy: CI pushes image once, replicates, then updates region B first (canary region), verifies, then region A — or the reverse by policy.
2. Failover: accelerator health checks shift endpoints; ECS services in surviving region scale to full desired count.
3. Data: writes follow the primary-region policy; promotion runbook is automated and drilled.

## Key design decisions

- **Warm vs pilot-light standby:** Warm (running, scaled-down) for minutes-level RTO; pilot-light (data replicated, app off) for cost, accepting slower recovery.
- **Deploy order:** Secondary-first deploys prove the release before primary traffic sees it.

## Reliability

Health checks must reflect real user paths (deep health endpoint, but not so deep that a dependency blip fails both regions). Test failover quarterly; measure actual RTO/RPO against targets.

## Security

Identical security groups/IAM from modules; SCPs restrict regions; centralised CloudTrail/GuardDuty aggregation.

## Cost considerations

Fargate standby tasks at minimum count + data replication; Global Accelerator and cross-region transfer priced in; scale standby only on failover signals.

## Failure modes

| Failure | Response |
|---|---|
| Regional impairment | Accelerator shifts traffic; watch task startup and DB promotion time. |
| Bad global deploy | Region-by-region rollout contains blast radius; halt pipeline on SLO burn. |

## Observability checklist

- [ ] Golden signals per service: latency, traffic, errors, saturation
- [ ] SLOs defined at the user boundary with burn-rate alerts
- [ ] Structured logs shipped centrally with retention set
- [ ] Distributed traces across service boundaries (OpenTelemetry)
- [ ] Dashboards linked from alerts; every alert links a runbook
- [ ] Synthetic checks on critical user journeys

## Delivery & operations checklist

- [ ] Infrastructure as code; peer-reviewed plans; no console changes
- [ ] Immutable artefacts promoted by digest; automated rollback rehearsed
- [ ] Backups taken **and restores tested** on a schedule
- [ ] Capacity headroom for AZ loss / traffic spike, explicitly sized
- [ ] Game-day / failover drill at least quarterly
- [ ] Cost tagged by team/environment/project and reviewed weekly

## When not to use this

As with EKS multi-region: only when SLOs, regulation or latency demand it. Complexity is a reliability risk of its own.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
