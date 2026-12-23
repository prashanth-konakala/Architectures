# Deployment Architecture — AWS EKS

A single-region, multi-Availability-Zone deployment on Amazon EKS for containerised microservices.

## Diagram

```mermaid
flowchart LR
    User[Users / Clients] -->|HTTPS| R53[Route 53 DNS]
    R53 --> CF[CloudFront + WAF]
    CF -->|TLS| ALB[Application Load Balancer]
    subgraph VPC[AWS VPC — 3 Availability Zones]
        subgraph Public[Public subnets]
            ALB
            NAT[NAT Gateways]
        end
        subgraph Private[Private subnets]
            subgraph EKS[Amazon EKS cluster]
                ING[Ingress controller] --> API[API services]
                API --> SVC[Domain microservices]
                SVC --> WRK[Async workers]
            end
            RDS[(RDS / Aurora Multi-AZ)]
            CACHE[(ElastiCache Redis)]
            MQ[SQS / EventBridge]
        end
    end
    ALB --> ING
    SVC --> RDS
    SVC --> CACHE
    WRK --> MQ
    SVC -->|outbound via| NAT
    ECR[Amazon ECR] -->|image pull| EKS
    CICD[CI/CD pipeline] -->|deploy manifests / Helm| EKS
    EKS --> OBS[CloudWatch, Prometheus, Grafana, tracing]
    SEC[Secrets Manager + IRSA] --> EKS
```

## Components

- **Edge:** Route 53, CloudFront and WAF filter and cache traffic before the ALB.
- **Compute:** EKS managed node groups or Fargate profiles across three AZs; namespaces isolate teams/environments.
- **Data:** Aurora/RDS Multi-AZ, ElastiCache, SQS/EventBridge for asynchronous work.
- **Platform:** ECR for images, IRSA for pod-level IAM, Secrets Manager for secrets, cert-manager/ACM for TLS.

## Traffic and deployment flow

Requests flow DNS → CloudFront/WAF → ALB → Ingress → service pods. Deployments are GitOps or pipeline-driven: build and scan an image, push to ECR, then apply Helm/Kustomize manifests with rolling updates, readiness probes and PodDisruptionBudgets.

## High availability and disaster recovery

Spread nodes and pods across AZs with topology-spread constraints and anti-affinity. Use Multi-AZ data services, automated backups and infrastructure as code so the cluster can be rebuilt in another region; test restores regularly.

## Observability

Centralised logs, golden-signal dashboards (latency, traffic, errors, saturation), distributed tracing, and alerts tied to SLO burn rate rather than raw CPU.

## Security

Private subnets for workloads, least-privilege IRSA, network policies, image scanning, signed images, WAF rules and encryption in transit and at rest.

## Scaling

Horizontal Pod Autoscaler on CPU/custom metrics, Cluster Autoscaler or Karpenter for nodes, and load/stress/capacity testing to validate limits before peak events.

## Trade-offs

EKS gives Kubernetes portability and a rich ecosystem, at the cost of more platform complexity than a fully managed container service. It suits teams that need Kubernetes features and are ready to operate them.
