# Blue/Green Deployments on ECS

> Blue/green on ECS with Spinnaker / CodeDeploy: two target groups, test listener for validation, weighted traffic shifting, Dynatrace/Datadog/Splunk-alarm-driven automatic rollback.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v4.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart TB
    U[Users] --> ALB[ALB production listener :443]
    TEST[Validation traffic] --> TL[ALB test listener :8443]
    ALB -->|weighted| TG1[Target group blue<br/>task set v1]
    ALB -.->|shift weights| TG2[Target group green<br/>task set v2]
    TL --> TG2
    CD[CodeDeploy] --> TG1
    CD --> TG2
    CW[Dynatrace/Datadog/Splunk alarms:<br/>5xx, latency] --> CD
    CD -->|alarm| RB[Rollback to blue]
```

## Context — when this fits

ECS services needing controlled cutover with pre-production validation on the real infrastructure — test listener hits green tasks before any user traffic moves.

## Components

| Component | Role |
|---|---|
| Deployment controller | ECS service with CODE_DEPLOY controller, or ECS native blue/green where available |
| Target groups | Blue and green target groups on one ALB; prod + test listeners |
| Hooks | Lambda lifecycle hooks: BeforeInstall, AfterAllowTestTraffic, BeforeAllowTraffic, AfterAllowTraffic |
| Alarms | Dynatrace/Datadog/Splunk alarms wired to auto-rollback |

## How it works

1. New task set (green) starts, registers to green target group.
2. Validation traffic via test listener + hook Lambdas run smoke/integration checks.
3. Traffic shifts (all-at-once, linear, or canary steps) while alarms watch.
4. After bake/termination wait, blue task set is terminated; rollback before that is a weight flip.

## Key design decisions

- **Shift strategy:** Canary (e.g. 10% for 10 min) for risky changes; all-at-once only for trivial ones.
- **Termination wait:** Long enough to catch slow-burn errors, short enough to bound double-running cost.

## Reliability

Deployment circuit breaker concepts still apply to task health; alarms on ALB 5xx and target response time; database expand-contract discipline as with EKS blue/green.

## Security

Test listener restricted by security group / internal only; hook Lambdas least-privilege; secrets identical across colours unless rotating deliberately.

## Cost considerations

Double tasks during deployment + bake; Fargate makes this purely time-based — keep bake windows purposeful.

## Failure modes

| Failure | Response |
|---|---|
| Green unhealthy | Never receives prod traffic; deployment fails safe. |
| Alarm during shift | CodeDeploy rolls traffic back to blue automatically. |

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

Internal low-traffic services: ECS rolling update with circuit breaker is simpler and sufficient.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
