# Reliability & Incident Response Architecture

> How incidents are detected, declared, mitigated and learned from: SLO-based alerting, on-call with runbooks, incident roles, blameless post-incident reviews, and error-budget policy.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v2.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart LR
    SYS[Production systems] --> OBS[Metrics, logs, traces<br/>synthetic checks]
    OBS --> ALERT[SLO burn-rate alerts]
    ALERT --> PAGE[Pager / on-call rota]
    PAGE --> TRIAGE[Triage: impact? scope?]
    TRIAGE --> INC[Declare incident<br/>lead + comms + ops]
    INC --> MIT[Mitigate first:<br/>rollback, failover, shed load]
    MIT --> COMMS[Status updates<br/>stakeholders / users]
    MIT --> FIX[Root-cause fix]
    FIX --> PIR[Blameless post-incident review]
    PIR --> ACTIONS[Tracked actions<br/>error-budget policy] --> SYS
```

## Context — when this fits

Reliability is a socio-technical system. Tools detect; people decide. This architecture defines both halves so 3 a.m. behaviour is rehearsed, not improvised.

## Components

| Component | Role |
|---|---|
| Detection | SLO burn-rate paging, synthetic user journeys, dependency health |
| On-call | Sustainable rota, follow-the-sun where possible, compensation/time-off policy |
| Incident roles | Incident lead (decides), operations (fixes), communications (updates), scribe (timeline) |
| Runbooks | Linked from every alert; first three checks and mitigation options |
| Comms | Internal channel + status page templates; update cadence by severity |
| Learning | Blameless PIR within days; actions tracked to completion with owners/dates |

## How it works

1. Alert fires on user impact -> on-call acknowledges (escalates if not) -> triage impact/scope.
2. Declare severity; assign roles; open incident channel and timeline.
3. Mitigate before diagnosing deeply: rollback, failover, feature-flag off, shed load.
4. Communicate on cadence even if the update is 'still investigating'.
5. Resolve, verify SLO recovery, then PIR: timeline, contributing factors, actions.

## Key design decisions

- **Severity matrix:** Defined by user impact and data risk, agreed in advance — not negotiated mid-incident.
- **Error-budget policy:** Budget exhausted = reliability work pre-empts features (see observability SLO guide).
- **Toil budget:** Cap repetitive manual work; automate or delete the toil source.

## Reliability

Game-days and chaos experiments in staging (then carefully in prod) validate runbooks and failover. Measure MTTA/MTTR and alert precision; delete or fix noisy alerts monthly.

## Security

Incident process includes security incidents: preserve evidence, involve security early, pre-agreed external-notification path. Break-glass access is logged and reviewed.

## Cost considerations

On-call load is a cost: page volume targets per rota, alert-quality reviews, and staffing the rota so it is humane and sustainable.

## Failure modes

| Failure | Response |
|---|---|
| Alert storm | Group by service/SLO, suppress downstream symptoms, one incident not fifty pages. |
| Key person unavailable | Runbooks + cross-training + secondary on-call; no single-person knowledge silos. |
| Mitigation makes it worse | Prefer reversible actions first; one change at a time with a named owner. |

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

Never optional at production scale — but keep the process proportional. A small team needs severity levels, a rota and PIRs, not a 40-page handbook.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
