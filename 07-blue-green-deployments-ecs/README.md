# Blue-Green Deployments — ECS

Zero-downtime releases on ECS using AWS CodeDeploy blue/green with two ALB target groups.

## Diagram

```mermaid
flowchart LR
    User[Users] --> ALB[Application Load Balancer]
    ALB -->|production listener| TG_BLUE[Blue target group — v1 tasks]
    ALB -.->|test listener| TG_GREEN[Green target group — v2 tasks]
    subgraph ECS[Amazon ECS — Fargate]
        TG_BLUE --> BLUE[ECS tasks v1]
        TG_GREEN --> GREEN[ECS tasks v2]
    end
    CICD[CI/CD pipeline] -->|new task definition| CD[AWS CodeDeploy]
    CD -->|create green task set| GREEN
    CD -->|shift listener traffic| ALB
    TEST[Smoke tests on test listener] --> TG_GREEN
    GREEN --> DB[(Shared database — backward-compatible schema)]
    BLUE --> DB
    GREEN --> OBS[CloudWatch metrics and alarms]
    OBS -->|alarm triggers rollback| CD
```

## Components

- One ECS service, two target groups (blue/green), a production listener and a test listener.
- CodeDeploy orchestrates the green task set, traffic shifting (all-at-once, linear or canary) and rollback on CloudWatch alarms.

## Traffic and deployment flow

1. CodeDeploy starts green tasks and registers them in the green target group. 2. Smoke tests run against the test listener. 3. Production traffic shifts to green. 4. Blue tasks are kept for a bake period, then terminated.

## High availability and disaster recovery

Rollback shifts the listener back to blue while it still exists. Schema changes use expand-and-contract so v1 and v2 share the database safely.

## Observability

Alarms on 5xx rate, latency and unhealthy hosts gate the shift and trigger automatic rollback.

## Security

Task IAM roles and security groups are identical for both colours; images are scanned and signed before deployment.

## Scaling

Green runs at full desired count before cutover; auto scaling mirrors blue. Load and capacity testing validate the new version.

## Trade-offs

Temporarily double task cost and CodeDeploy configuration overhead, in exchange for controlled shifts and fast, safe rollback without Kubernetes tooling.
