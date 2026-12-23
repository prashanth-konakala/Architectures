# AWS Multi-Region Architecture with EKS

> Active-active (or active-passive) EKS across two AWS regions: global traffic steering, replicated data, per-region Spinnaker pipelines, and a tested failover that does not depend on heroics.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v2.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart TB
    U[Users] --> GA[Route 53 latency / health routing<br/>or AWS Global Accelerator]
    subgraph R1[Region A - primary]
        GA --> ALB1[ALB] --> EKS1[EKS cluster A]
        EKS1 --> DB1[(Aurora Global DB<br/>primary)]
        EKS1 --> S3A[(S3 bucket A)]
    end
    subgraph R2[Region B - secondary]
        GA --> ALB2[ALB] --> EKS2[EKS cluster B]
        EKS2 --> DB2[(Aurora Global DB<br/>secondary, promotable)]
        EKS2 --> S3B[(S3 bucket B)]
    end
    DB1 <-->|replication| DB2
    S3A <-->|cross-region replication| S3B
    GIT[Bitbucket + Jenkins/Jules] --> SPIN1[Spinnaker A] --> EKS1
    GIT --> SPIN2[Spinnaker B] --> EKS2
```

## Context — when this fits

Workloads with strict availability/latency or data-residency needs that justify multi-region cost and complexity. The hard part is data consistency and failover discipline, not running two clusters.

## Components

| Component | Role |
|---|---|
| Traffic steering | Route 53 health/latency routing or Global Accelerator anycast IPs |
| Clusters | Independent EKS per region; identical manifests deployed per region via Spinnaker pipelines, region values as overlays |
| Database | Aurora Global Database / DynamoDB global tables; explicit write-region policy |
| Object storage | S3 Cross-Region Replication with versioning |
| Queues/events | Regional queues with replay/idempotency; avoid cross-region synchronous calls |
| Secrets/config | Replicated via Secrets Manager multi-region; config versioned in Bitbucket and applied by the pipeline |

## How it works

1. Normal: users land in the nearest healthy region; writes go to the designated primary data region (active-passive writes) or are conflict-resolved (active-active, only if the data model allows).
2. Failover: health checks fail -> DNS/accelerator shifts traffic -> secondary DB promoted if needed -> Spinnaker pipelines already keep the app version in sync across regions.
3. Failback: planned, rehearsed, with replication caught up and writes reconciled — never automatic and untested.

## Key design decisions

- **Active-active vs active-passive:** Active-passive is the sane default; active-active only with conflict-tolerant data (DynamoDB global tables, CRDTs) and idempotent APIs.
- **RPO/RTO first:** Choose numbers with the business; they dictate replication mode and cost.
- **Independent clusters:** No cross-region control-plane dependency; each region must run alone.

## Reliability

Game-days: regularly shift a slice of traffic and run failover drills; synthetic checks per region; capacity in secondary sized for full load (or an explicit, agreed degraded mode).

## Security

Consistent IAM/IRSA via IaC in both regions; data-residency rules enforced by SCPs; encryption keys per region (KMS multi-region keys where appropriate); audit logs centralised.

## Cost considerations

Roughly 2x baseline plus cross-region data transfer; keep secondary warm-but-small only if RTO allows scale-up time; replicate only data that needs it.

## Failure modes

| Failure | Response |
|---|---|
| Region outage | Traffic shifts; DB promotion is the long pole — automate and drill it. |
| Replication lag | Read-your-writes breaks; route writes/reads accordingly or use session consistency. |
| Split-brain writes | Prevent by single-writer policy and fencing during promotion. |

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

If multi-AZ already meets the SLO, multi-region adds cost and failure modes. Most systems should master backups, AZ resilience and fast restore first.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
