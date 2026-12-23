# DevOps Delivery Pipeline (CI/CD)

> From commit to production with quality and security gates: build once, scan everything, promote the same immutable artefact through environments, deploy by Spinnaker, verify by SLO.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v2.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart LR
    DEV[Developer] --> PR[Pull request]
    PR --> CI[CI: lint, unit tests,<br/>SAST, dependency scan]
    CI --> BUILD[Build image<br/>SBOM + sign]
    BUILD --> REG[Registry: ECR<br/>immutable digest]
    REG --> STG[Deploy staging<br/>integration + contract tests]
    STG --> GATE{Approval / policy gate}
    GATE --> PROD[Production deploy<br/>canary or blue/green]
    PROD --> VERIFY[SLO verification<br/>auto-rollback on burn]
    SPIN[Spinnaker pipeline] --> STG
    SPIN --> PROD
```

## Context — when this fits

The delivery system is a product: its users are engineers, its SLO is lead time with safety. This architecture covers the path every change takes, on EKS or ECS.

## Components

| Component | Role |
|---|---|
| CI | Fast feedback: lint, unit tests, SAST, secret scanning, dependency/CVE scan |
| Artefact | One immutable image per commit, SBOM generated, signed (cosign), promoted by digest |
| CD | Spinnaker blue-green/canary for Kubernetes (EKS) and ECS, with AWS CodeDeploy where ECS-native shifting fits; IaC via Terraform with plan review; Bitbucket source, Jenkins/Jules + Maven CI, images in ECR |
| Environments | Ephemeral PR envs where feasible; staging mirrors prod topology at smaller scale |
| Verification | Smoke tests, synthetic checks, SLO burn analysis with automatic rollback |

## How it works

1. PR: automated checks + review; merge to main triggers build.
2. Build once: image + SBOM + signature stored; never rebuild per environment.
3. Promote: same digest to staging, run integration/contract/performance checks (load and stress testing against agreed budgets).
4. Release: progressive delivery (canary/blue-green), feature flags decouple deploy from release.
5. Verify: dashboards and burn-rate alerts decide success; rollback is automated and rehearsed.

## Key design decisions

- **Trunk-based development:** Short-lived branches + flags beat long-lived release branches for lead time.
- **Policy as code:** OPA/Kyverno admission: signed images, resource limits, no privileged pods — enforced, not documented-and-hoped.
- **Pipeline speed budget:** CI under ~10 minutes or engineers route around it; parallelise and cache.

## Reliability

Pipeline itself is tier-1: runners autoscaled, artefacts replicated, break-glass manual deploy path documented and drilled. Flaky tests are quarantined and fixed, never silently retried forever.

## Security

OIDC federation from CI to AWS (no long-lived keys), least-privilege deploy roles per environment, secrets never in images/logs, provenance attestations (SLSA-style).

## Cost considerations

Ephemeral environments auto-expire; spot runners for CI; cache layers/dependencies; delete stale images by lifecycle policy.

## Failure modes

| Failure | Response |
|---|---|
| Bad artefact promoted | Digest pinning + rollback to previous digest; staging gates catch most. |
| Registry/CI outage | Deploys pause, production keeps running; cached artefacts allow emergency rollback. |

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

There is no 'when not' for delivery discipline — scale the machinery to team size. A two-person team needs the same principles with far fewer tools.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
