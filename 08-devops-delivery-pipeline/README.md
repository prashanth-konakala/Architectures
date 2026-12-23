# DevOps Delivery Pipeline

A trunk-based CI/CD pipeline from commit to production on EKS or ECS, with quality and security gates.

## Diagram

```mermaid
flowchart LR
    DEV[Developer] -->|pull request| GIT[Git repository]
    GIT --> CI[CI: build, unit and contract tests]
    CI --> SCAN[SAST, dependency and secret scanning]
    SCAN --> IMG[Build container image + SBOM]
    IMG --> ECR[Amazon ECR — signed, scanned]
    ECR --> DEVENV[Deploy to dev]
    DEVENV --> TEST[Integration, smoke and load tests]
    TEST --> STAGE[Deploy to staging]
    STAGE --> APPROVE{Manual approval for production}
    APPROVE -->|approved| PROD[Blue-green / canary deploy to EKS or ECS]
    APPROVE -->|rejected| GIT
    PROD --> VERIFY[Synthetic checks and SLO analysis]
    VERIFY -->|healthy| DONE[Release complete]
    VERIFY -->|unhealthy| ROLLBACK[Automatic rollback]
    IAC[Terraform / CDK infrastructure as code] --> DEVENV
    IAC --> STAGE
    IAC --> PROD
```

## Components

- **Source control:** trunk-based development, protected branches, required reviews.
- **CI:** fast tests first, then scanning, image build with SBOM and signing.
- **CD:** GitOps (Argo CD/Flux) for EKS or CodeDeploy/ECS rolling and blue-green for ECS; environments promoted with the same immutable image.
- **Infrastructure:** Terraform/CDK modules reviewed like application code.

## Traffic and deployment flow

Every merge builds one immutable artefact that flows dev → staging → production. Production uses blue-green or canary with automated analysis and rollback; feature flags decouple release from deployment.

## High availability and disaster recovery

Pipelines are code and reproducible; artefacts are retained for rollback. Deployment tooling must not be a single point of failure for running production.

## Observability

DORA metrics (deployment frequency, lead time, change failure rate, recovery time), pipeline duration dashboards and release annotations on service graphs.

## Security

OIDC-based cloud credentials (no long-lived keys), least-privilege deploy roles per environment, signed images verified at admission/deploy time.

## Scaling

Parallel test shards, cached builds and ephemeral preview environments; load, stress and capacity tests run on schedule and before peak events.

## Trade-offs

More gates slow individual releases but raise confidence; keep the pipeline fast (target under 15 minutes to staging) so teams do not bypass it.
