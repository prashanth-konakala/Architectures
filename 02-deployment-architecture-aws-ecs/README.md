# Deployment Architecture on AWS ECS (Fargate)

> Container platform without servers to manage: ECS on Fargate behind an ALB, task-level IAM, service discovery, and blue/green-capable deployments via CodeDeploy or ECS rolling updates.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v2.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart TB
    U[Users] --> R53[Route 53] --> WAF[AWS WAF] --> ALB[Application Load Balancer]
    subgraph VPC[VPC - private subnets, 3 AZs]
        ALB --> ECS[ECS Service<br/>Fargate tasks, auto-scaling]
        ECS --> RDS[(RDS / Aurora Multi-AZ)]
        ECS --> REDIS[(ElastiCache)]
        ECS --> SQS[SQS queues] --> WORK[Worker service]
    end
    ECS -->|task IAM role| S3[(S3)]
    CI[CI pipeline] --> ECR[ECR] --> DEPLOY[ECS deployment / CodeDeploy] --> ECS
    ECS --> CW[CloudWatch Logs, metrics, alarms]
    ECS --> XRAY[OpenTelemetry / X-Ray traces]
```

## Context — when this fits

Teams that want containers, AWS-native operations and minimal platform toil. Fargate removes node management entirely; you trade Kubernetes portability and scheduling control for simplicity.

## Components

| Component | Role |
|---|---|
| ECS cluster | Logical grouping; capacity providers Fargate / Fargate Spot |
| Task definition | CPU/memory, image, env, secrets, log config — versioned like code |
| Service | Desired count, deployment config, ALB target group, auto-scaling |
| Identity | Task IAM role per service; execution role only pulls images/secrets |
| Networking | awsvpc mode: each task gets its own ENI/security group |
| Delivery | CI -> ECR -> update service (rolling) or CodeDeploy blue/green |

## How it works

1. Request: ALB health-checks tasks and routes only to healthy ones across AZs.
2. Deploy: new task definition revision -> new tasks start -> health checks pass -> old tasks drain (connection draining on target group).
3. Scale: target-tracking on CPU/memory or ALB requests-per-target; queue workers scale on SQS depth.
4. Async: producers enqueue to SQS; worker service scales independently; DLQ captures poison messages.

## Key design decisions

- **Fargate vs EC2 launch type:** Fargate by default; EC2 only for GPU, special kernels, or steady-state cost at large scale.
- **Rolling vs blue/green:** Rolling is simpler; blue/green gives instant rollback and pre-traffic validation (architecture 07).
- **Service Connect / Cloud Map:** Use for service-to-service discovery instead of hard-coded endpoints.

## Reliability

Minimum healthy percent + deployment circuit breaker with automatic rollback; multi-AZ task placement; health-check grace periods tuned to real startup time; separate worker services so batch load cannot starve the API.

## Security

Private subnets, security groups per service (ALB -> app -> data, least ports); secrets from Secrets Manager/SSM injected at task start; no SSH, no host to patch; ECR scanning and immutable tags.

## Cost considerations

Fargate Spot for workers/batch; right-size task CPU/memory from CloudWatch utilisation; Savings Plans for steady baseline; watch NAT/data-transfer charges for chatty services.

## Failure modes

| Failure | Response |
|---|---|
| Bad task revision | Circuit breaker halts and rolls back automatically. |
| AZ impairment | Service reschedules tasks into healthy AZs; keep desired count headroom. |
| Dependency outage | Timeouts, retries with backoff/jitter, circuit breakers in app code; queues absorb spikes. |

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

If you need Kubernetes operators, DaemonSets, custom schedulers, or multi-cloud portability, use EKS. If workloads are event-driven and spiky with tiny requests, consider Lambda.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
