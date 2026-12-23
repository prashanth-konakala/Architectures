# Blue-Green Deployments — EKS

Zero-downtime releases on EKS by running two versions side by side and switching traffic once the new version is proven.

## Diagram

```mermaid
flowchart LR
    User[Users] --> ALB[ALB / Ingress with weighted routing]
    subgraph EKS[Amazon EKS cluster]
        subgraph BLUE[Blue — current version v1]
            B1[Pods v1]
        end
        subgraph GREEN[Green — new version v2]
            G1[Pods v2]
        end
        SVC[Service / Ingress selector] -->|100% before cutover| B1
        SVC -.->|shift after checks| G1
    end
    ALB --> SVC
    CICD[CI/CD + Argo Rollouts] -->|deploy green| G1
    CICD -->|smoke tests, analysis| G1
    G1 --> DB[(Shared database — backward-compatible schema)]
    B1 --> DB
    G1 --> OBS[Metrics, logs, traces]
    OBS -->|error / latency analysis| CICD
    CICD -->|promote or roll back selector| SVC
```

## Components

- Two deployments (blue and green) behind one Service/Ingress; tools such as Argo Rollouts automate promotion and analysis.
- Weighted ALB target groups or Ingress weights for gradual shifting if a canary-style ramp is wanted.

## Traffic and deployment flow

1. Deploy green with no production traffic. 2. Run smoke and contract tests against green. 3. Shift traffic (all at once or in steps) while watching error rate and latency. 4. Keep blue running for instant rollback, then scale it down.

## High availability and disaster recovery

Rollback is a selector change, not a redeploy. Database changes must be backward-compatible (expand-and-contract migrations) so both versions can run against the same schema.

## Observability

Compare blue vs green dashboards; automated analysis aborts promotion if errors or p95 latency breach thresholds.

## Security

Same IRSA roles and network policies for both colours; image signing and scanning gate promotion.

## Scaling

Green is sized for full production load before cutover; HPA settings mirror blue. Capacity and load testing verify green under peak traffic.

## Trade-offs

Double the pod footprint during a release and more moving parts, in exchange for near-instant rollback and no mixed-version traffic.
