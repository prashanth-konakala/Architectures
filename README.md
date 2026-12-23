# Architectures

Architecture diagrams and documentation for AWS EKS, ECS, multi-region deployments, hybrid Kafka, blue-green releases, DevOps delivery and reliability. Each folder contains a Mermaid diagram (rendered by GitHub) plus plain-English notes on components, traffic/deployment flow, high availability and disaster recovery, observability, security, scaling and trade-offs.

## Index

| # | Architecture | What it covers |
| --- | --- | --- |
| 01 | [Deployment Architecture — AWS EKS](01-deployment-architecture-aws-eks/) | Single-region, multi-AZ EKS behind CloudFront, WAF and ALB |
| 02 | [Deployment Architecture — AWS ECS](02-deployment-architecture-aws-ecs/) | Single-region, multi-AZ ECS/Fargate behind CloudFront, WAF and ALB |
| 03 | [AWS Multi-Region — EKS](03-aws-multi-region-eks/) | Two-region EKS with Route 53/Global Accelerator and replicated data |
| 04 | [AWS Multi-Region — ECS](04-aws-multi-region-ecs/) | Two-region ECS/Fargate with replicated data |
| 05 | [On-Premises Kafka with AWS EKS/ECS](05-on-prem-kafka-aws-eks-ecs/) | Hybrid event streaming over Direct Connect/VPN into EKS or ECS consumers |
| 06 | [Blue-Green Deployments — EKS](06-blue-green-deployments-eks/) | Blue/green releases on Kubernetes with instant rollback |
| 07 | [Blue-Green Deployments — ECS](07-blue-green-deployments-ecs/) | CodeDeploy blue/green with two ALB target groups |
| 08 | [DevOps Delivery Pipeline](08-devops-delivery-pipeline/) | CI/CD from commit to production with quality and security gates |
| 09 | [Reliability and Incident Response](09-reliability-incident-response/) | SLOs, observability, on-call and blameless post-incident reviews |

## How to read these

Start with 01 or 02 for a single-region baseline, then 03/04 for regional resilience, 06/07 for release strategy, 08 for delivery, and 09 for operating what you ship. Diagrams use generic, public-safe building blocks and can be adapted to a specific workload.
