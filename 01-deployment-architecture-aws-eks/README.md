# Deployment Architecture on AWS EKS

> A production-shaped Kubernetes platform on Amazon EKS: managed control plane, Karpenter/managed node groups across three AZs, ALB ingress, IRSA for pod-level AWS access, and Spinnaker blue-green delivery.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v3.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart TB
    U[Users] --> R53[Route 53] --> WAF[AWS WAF] --> ALB[Application Load Balancer]
    ALB --> ING[Ingress / Gateway API]
    subgraph EKS[Amazon EKS - 3 AZs]
        ING --> SVC[Services] --> PODS[App pods<br/>HPA + PodDisruptionBudgets]
        PODS --> KAR[Karpenter / managed node groups]
    end
    PODS -->|IRSA| AWS[AWS APIs: S3, SQS, DynamoDB]
    PODS --> RDS[(RDS / Aurora<br/>Multi-AZ)]
    PODS --> REDIS[(ElastiCache Redis)]
    GIT[Bitbucket] --> SPIN[Spinnaker] --> EKS
    CI[Jenkins/Jules CI: Maven build, test, scan] --> ECR[Amazon ECR] --> SPIN
    EKS --> OBS[Dynatrace, Splunk, Datadog, OTel]
```

## Context — when this fits

Teams standardising on Kubernetes who want AWS-managed control plane, portable workloads, and fine-grained scaling. EKS removes control-plane operations; you still own nodes, networking, add-ons and workload reliability.

## Components

| Component | Role |
|---|---|
| EKS control plane | Managed Kubernetes API across AZs |
| Node capacity | Karpenter for elastic, right-sized nodes; managed node groups for stable baseline |
| Ingress | AWS Load Balancer Controller (ALB) or Gateway API; TLS via ACM |
| Identity | IRSA (IAM Roles for Service Accounts) — no node-wide credentials |
| Storage | EBS CSI (gp3) for block, EFS where shared POSIX is truly needed |
| Delivery | Spinnaker blue-green/canary pipelines; Jenkins/Jules builds with Maven, scans and pushes images into ECR; Bitbucket is the source |
| Observability | Dynatrace, Splunk, Datadog and OpenTelemetry (recently adopted); CloudWatch for control-plane logs |

## How it works

1. Request: Route 53 -> WAF -> ALB -> Ingress -> Service -> healthy pods only (readiness gates traffic).
2. Deploy: merge in Bitbucket -> Jenkins/Jules builds with Maven, tests, scans, pushes immutable image tag/digest to ECR -> Spinnaker deploys the new version (blue-green/canary with ALB weighted target groups) honouring PodDisruptionBudgets.
3. Scale: HPA scales pods on CPU/custom metrics; Karpenter provisions nodes when pods are pending, consolidates when idle.
4. Data: pods reach RDS/ElastiCache in private subnets; AWS API calls use short-lived IRSA credentials.

## Key design decisions

- **Karpenter vs cluster-autoscaler:** Karpenter provisions right-sized nodes directly and consolidates; keep a small managed node group for system pods.
- **ALB vs NLB ingress:** ALB for HTTP routing/WAF; NLB only for raw TCP or extreme throughput.
- **Namespace per team/env:** Blast-radius and quota boundary; NetworkPolicies default-deny between namespaces.

## Reliability

Spread pods with topology spread constraints across AZs; PDBs prevent voluntary disruptions taking a service down; readiness/liveness probes are distinct (readiness gates traffic, liveness restarts deadlocks). Back up etcd-managed state via Git (desired state) and Velero-style backups for PVs. Test AZ failure by draining nodes in staging.

## Security

Private subnets for nodes/data, public only for ALB/NAT; IRSA least-privilege per service; image scanning + admission policy (signed images, no privileged pods); secrets via External Secrets / Secrets Manager; EKS API endpoint private or IP-restricted.

## Cost considerations

Karpenter consolidation + Spot for fault-tolerant workloads; right-size requests from VPA recommendations; gp3 volumes; delete idle load balancers; tag everything for FinOps attribution.

## Failure modes

| Failure | Response |
|---|---|
| AZ impairment | Pods reschedule to surviving AZs if capacity headroom exists; pre-provision buffer or accept slower scale-up. |
| Bad deploy | Spinnaker rollback to the previous version/digest (traffic flip via ALB target groups); automated rollback on SLO burn in Splunk/Dynatrace analysis. |
| Node pressure | Priority classes evict low-priority batch first; alerts on saturation before eviction storms. |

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

If the team has no Kubernetes skills and workloads are simple containers, ECS (next architecture) is less machinery. Kubernetes earns its keep with portability, ecosystem operators, or complex scheduling.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
