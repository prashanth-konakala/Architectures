# Blue/Green Deployments on EKS

> Zero-downtime releases on Kubernetes: two full versions side by side, traffic shifted by weight, automated analysis, and instant rollback by flipping traffic back.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v3.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart TB
    U[Users] --> ALB[ALB / Ingress weights]
    ALB -->|100% stable| BLUE[Blue: v1 pods]
    ALB -.->|0% then 10/50/100%| GREEN[Green: v2 pods]
    GIT[Bitbucket + Jenkins/Jules] --> SPIN[Spinnaker canary/blue-green]
    SPIN --> BLUE
    SPIN --> GREEN
    OBS[Splunk / Dynatrace SLO analysis] --> SPIN
    SPIN -->|error burn or latency breach| RB[Automatic rollback:<br/>traffic back to blue]
```

## Context — when this fits

High-risk releases where rollback must be seconds, not a redeploy. Blue/green trades double capacity during release for safety and clean cutover.

## Components

| Component | Role |
|---|---|
| Controller | Spinnaker canary/blue-green pipeline managing ReplicaSets and ALB weighted target-group traffic, gated by Splunk/Dynatrace analysis |
| Traffic shifting | ALB target-group weights / NGINX or Gateway API weighted routes |
| Analysis | Splunk/Dynatrace queries: error rate, p95 latency, saturation — gates each step |
| Database changes | Expand-contract migrations so both versions run against one schema |

## How it works

1. Deploy green alongside blue; run smoke tests against green via preview URL/header routing.
2. Shift 10% -> analyse -> 50% -> analyse -> 100%, pausing or auto-rolling-back on SLO breach.
3. Keep blue warm for an agreed bake period; then scale blue down (it becomes the next green).

## Key design decisions

- **Blue/green vs canary:** Blue/green = two full versions, coarse steps, instant rollback. Canary = small % first, finer risk control, slower. Spinnaker supports both patterns.
- **Stateful changes:** Never couple a destructive schema change to a blue/green cutover; expand first, contract later.

## Reliability

Rollback is a traffic flip, tested regularly. Analysis templates must use user-facing SLIs, not CPU. Ensure capacity headroom for 2x pods during release (Karpenter buffer / over-provisioning).

## Security

Preview endpoints authenticated/not publicly routable; same IRSA/image-signing policy for both colours.

## Cost considerations

Temporary double capacity; schedule large releases with headroom, scale old colour down promptly after bake.

## Failure modes

| Failure | Response |
|---|---|
| Green passes smoke, fails at 50% | Analysis halts and rolls back automatically; blue never stopped serving. |
| Shared dependency saturation | Both colours hit the same DB — load-test green's query patterns before shifting. |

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

Low-risk, frequently deployed services usually do better with rolling/canary deploys and fast automated rollback; blue/green's double capacity is wasted there.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
