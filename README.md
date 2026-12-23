# Architectures

> Reference architectures for running production systems on AWS —
> deployment platforms, multi-region design, hybrid streaming, safe
> releases, delivery pipelines and incident response.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.

Each architecture is a self-contained document with a polished visual
`diagram-v*.svg` (Lucid-style zones, labelled arrows and legend) plus the
editable Mermaid source it was drawn from,
component breakdown, design decisions, and reliability / security / cost
considerations. They are deliberately vendor-practical (AWS, Kubernetes,
ECS, Kafka) and written to be adapted, not copied blindly: placeholder
names and thresholds must be replaced and reviewed for your context.

## Index

| # | Architecture | Summary |
|---|---|---|
| [01](01-deployment-architecture-aws-eks/) | [Deployment Architecture on AWS EKS](01-deployment-architecture-aws-eks/README.md) | A production-shaped Kubernetes platform on Amazon EKS: managed control plane, Karpenter/managed node groups across three AZs, ALB ingress, IRSA for pod-level AWS access, and Spinnaker blue-green delivery. |
| [02](02-deployment-architecture-aws-ecs/) | [Deployment Architecture on AWS ECS (Fargate)](02-deployment-architecture-aws-ecs/README.md) | Container platform without servers to manage: ECS on Fargate behind an ALB, task-level IAM, service discovery, and blue/green-capable deployments via CodeDeploy or ECS rolling updates. |
| [03](03-aws-multi-region-eks/) | [AWS Multi-Region Architecture with EKS](03-aws-multi-region-eks/README.md) | Active-active (or active-passive) EKS across two AWS regions: global traffic steering, replicated data, per-region Spinnaker pipelines, and a tested failover that does not depend on heroics. |
| [04](04-aws-multi-region-ecs/) | [AWS Multi-Region Architecture with ECS](04-aws-multi-region-ecs/README.md) | Multi-region ECS/Fargate: identical services in two regions, global routing, replicated data tier, and infrastructure defined once in Terraform and applied per region. |
| [05](05-on-prem-kafka-aws-eks-ecs/) | [On-Premises Kafka Streaming to AWS EKS/ECS](05-on-prem-kafka-aws-eks-ecs/README.md) | Hybrid event streaming: Kafka on-premises as the system of record, securely bridged to AWS consumers on EKS/ECS with schema governance, idempotent processing and replay. |
| [06](06-blue-green-deployments-eks/) | [Blue/Green Deployments on EKS](06-blue-green-deployments-eks/README.md) | Zero-downtime releases on Kubernetes: two full versions side by side, traffic shifted by weight, automated analysis, and instant rollback by flipping traffic back. |
| [07](07-blue-green-deployments-ecs/) | [Blue/Green Deployments on ECS](07-blue-green-deployments-ecs/README.md) | Blue/green on ECS with CodeDeploy: two target groups, test listener for validation, weighted traffic shifting, CloudWatch-alarm-driven automatic rollback. |
| [08](08-devops-delivery-pipeline/) | [DevOps Delivery Pipeline (CI/CD)](08-devops-delivery-pipeline/README.md) | From commit to production with quality and security gates: build once, scan everything, promote the same immutable artefact through environments, deploy by Spinnaker, verify by SLO. |
| [09](09-reliability-incident-response/) | [Reliability & Incident Response Architecture](09-reliability-incident-response/README.md) | How incidents are detected, declared, mitigated and learned from: SLO-based alerting, on-call with runbooks, incident roles, blameless post-incident reviews, and error-budget policy. |

## How to read these

1. Start with the visual diagram (`diagram-v*.svg` in each folder) — if the shape does not match your constraints,
   the details will not save it.
2. Read **Key design decisions** and **When not to use this** before the
   component list; trade-offs matter more than tool names.
3. Use the checklists as review gates for your own design.

## Common principles across all nine

- **Design for failure:** AZs, regions, deploys and dependencies fail;
  the architecture decides whether users notice.
- **Automate the path to production:** immutable artefacts, Spinnaker pipelines/IaC,
  progressive delivery, rehearsed rollback.
- **Observe user impact:** SLOs and burn-rate alerts over infrastructure noise.
- **Security by identity:** short-lived, least-privilege credentials
  (IRSA, task roles, OIDC) — no long-lived keys.
- **Cost is an architecture property:** tagging, right-sizing and
  guardrails are designed in, not bolted on.

## License

MIT — see [LICENSE](LICENSE).
