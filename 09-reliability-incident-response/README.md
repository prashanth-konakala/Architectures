# Reliability and Incident Response

How services on EKS/ECS are kept reliable: SLOs, observability, on-call and a blameless incident process.

## Diagram

```mermaid
flowchart TD
    subgraph SIGNALS[Signals]
        METRICS[Metrics — golden signals]
        LOGS[Centralised logs]
        TRACES[Distributed traces]
        SYNTH[Synthetic checks]
    end
    SIGNALS --> ALERTS[SLO burn-rate alerts]
    ALERTS -->|page| ONCALL[On-call engineer]
    ONCALL --> TRIAGE[Triage: impact, severity, recent changes]
    TRIAGE --> MITIGATE[Mitigate: rollback, failover, scale, feature flag off]
    MITIGATE --> VERIFY{SLIs recovering?}
    VERIFY -->|no| TRIAGE
    VERIFY -->|yes| COMMS[Update stakeholders and status page]
    COMMS --> PIR[Blameless post-incident review]
    PIR --> ACTIONS[Tracked improvement actions]
    ACTIONS --> SIGNALS
    RUNBOOKS[Runbooks and dashboards] --> ONCALL
```

## Components

- **SLIs/SLOs:** availability and latency measured from the user's perspective, with an error budget that governs release pace.
- **Observability:** metrics, logs, traces and synthetics in one place, correlated by service and version.
- **On-call:** sustainable rotation, clear escalation, runbooks linked from every alert.

## Traffic and deployment flow

Releases are annotated on dashboards so regressions are tied to changes quickly. Mitigation favours rollback, traffic shifting or flag changes over debugging in production.

## High availability and disaster recovery

Multi-AZ by default, tested backups and restores, game days and chaos experiments in controlled blast radius, and documented RTO/RPO per service.

## Observability

Alert on symptoms and SLO burn rate, not causes; every page must be actionable. Dashboards show golden signals: latency, traffic, errors, saturation.

## Security

Incident access is least-privilege and audited; break-glass access is documented and reviewed after use.

## Scaling

Capacity planning from traffic forecasts, load/stress/capacity testing before peaks, and headroom targets with auto scaling.

## Trade-offs

Higher SLOs cost disproportionately more. Choose targets users actually need, and spend the error budget on reliability work when it runs low.
