# On-Premises Kafka Streaming to AWS EKS/ECS

> Hybrid event streaming: Kafka on-premises as the system of record, securely bridged to AWS consumers on EKS/ECS with schema governance, idempotent processing and replay.

By **Prashanth Konakala** — DevOps & Site Reliability Engineer.
Reference architecture: adapt names, regions, sizes and thresholds to your
context. Examples use placeholder values; review before any production use.

## Diagram

![Architecture diagram](diagram-v2.svg)

*Visual diagram above. Editable Mermaid source below — keep both in sync when the architecture changes.*

```mermaid
flowchart LR
    subgraph ONPREM[On-premises data centre]
        SRC[Source systems] --> KAFKA[(Kafka cluster<br/>Schema Registry)]
        KAFKA --> CONNECT[Kafka Connect / MirrorMaker 2]
    end
    CONNECT -->|TLS, private link / VPN / Direct Connect| MSK[Amazon MSK<br/>or Kafka on EKS]
    subgraph AWS[AWS]
        MSK --> CONS[Consumers on EKS / ECS]
        CONS --> DB[(RDS / DynamoDB)]
        CONS --> S3[(S3 data lake)]
        CONS --> DLQ[Dead-letter topic / SQS DLQ]
    end
    KAFKA -.->|schema compatibility checks| CONNECT
```

## Context — when this fits

Enterprises with on-premises systems of record that need cloud consumers (analytics, APIs, ML features) without a flag-day migration. Kafka is the buffer that makes hybrid safe: producers and consumers decouple in time and place.

## Components

| Component | Role |
|---|---|
| On-prem Kafka | Existing cluster; topics partitioned by key for ordering where needed |
| Bridge | MirrorMaker 2 / Kafka Connect / MSK Replicator over Direct Connect or VPN |
| Cloud landing | Amazon MSK (managed) or self-managed Kafka on EKS |
| Consumers | EKS/ECS services, consumer groups per use case, idempotent writes |
| Schema governance | Schema Registry, backward-compatibility rules enforced in CI |
| Dead-letter handling | DLQ topic + replay tooling; poison messages never block a partition forever |

## How it works

1. Produce: source systems publish events with stable keys and schema-versioned payloads.
2. Replicate: bridge copies topics to AWS with offset translation; lag is monitored as an SLO.
3. Consume: EKS/ECS consumers process at-least-once; idempotency keys make replays safe; offsets commit after successful writes.
4. Recover: consumer outage = lag grows, then drains; replay from retained offsets rebuilds downstream state.

## Key design decisions

- **MSK vs Kafka on EKS:** MSK for managed operations; EKS only if you need Kafka features/config MSK restricts and have platform depth.
- **At-least-once + idempotency:** Exactly-once end-to-end is rarely worth it; design consumers to be safely re-runnable.
- **Connectivity:** Direct Connect for predictable throughput; VPN as backup path; TLS + SASL/IAM auth everywhere.

## Reliability

Monitor consumer lag, replication lag and under-replicated partitions as first-class SLOs. Retention sized for worst-case consumer outage + replay. Backpressure: consumers scale on lag (KEDA on EKS / target tracking on ECS).

## Security

Private connectivity only (no public Kafka listeners), mTLS/SASL, ACLs per topic, encryption in transit and at rest, PII minimisation/tokenisation before events leave on-premises.

## Cost considerations

Direct Connect + data transfer dominate; compress events (snappy/zstd), replicate only needed topics, tiered storage for long retention instead of huge broker disks.

## Failure modes

| Failure | Response |
|---|---|
| Link outage | Events buffer on-premises within retention; consumers catch up on reconnect — size retention for this. |
| Schema break | Compatibility checks block incompatible producers in CI; consumers tolerate unknown fields. |
| Poison message | DLQ after bounded retries with full context for replay. |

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

If sources can publish directly to cloud-native queues/streams (SQS/EventBridge/Kinesis) and ordering/replay needs are modest, skip Kafka bridging complexity.

## Related architectures

See the [index](../README.md) for the full set: EKS and ECS deployment,
multi-region variants, Kafka hybrid streaming, blue/green delivery,
the CI/CD pipeline, and incident response.
