# On-Premises Kafka with AWS EKS / ECS

Hybrid event streaming: Kafka stays on-premises while consumers and APIs run on EKS or ECS in AWS, connected privately.

## Diagram

```mermaid
flowchart LR
    subgraph ONPREM[On-premises data centre]
        SRC[Source systems / producers] -->|produce events| KAFKA[Kafka cluster — brokers, Schema Registry]
        KAFKA --> MM[MirrorMaker 2 / Kafka Connect]
    end
    MM -->|private link: Direct Connect or VPN| TGW[AWS Transit Gateway]
    subgraph AWS[AWS VPC — private subnets]
        TGW --> MSK[Amazon MSK or replicated topics]
        MSK --> CONSUMERS[Consumer services]
        subgraph COMPUTE[EKS or ECS]
            CONSUMERS --> API[APIs and domain services]
            API --> DB[(Aurora / DynamoDB)]
            API --> CACHE[(ElastiCache)]
        end
        DLQ[Dead-letter topics / SQS DLQ]
        CONSUMERS -->|failed messages| DLQ
    end
    API -->|results / commands back| TGW
    CONSUMERS --> OBS[Metrics, logs, tracing, consumer-lag alerts]
    KAFKA --> OBS
```

## Components

- **On-premises:** producers, Kafka brokers with replication factor 3, Schema Registry, MirrorMaker 2 or Connect for replication.
- **Connectivity:** Direct Connect (preferred) or site-to-site VPN into a Transit Gateway; no public internet path for events.
- **AWS:** MSK as the landing cluster (or direct consumption over the private link), EKS/ECS consumers, data stores and DLQs.

## Traffic and deployment flow

Events are produced on-premises, replicated to AWS topics, and consumed idempotently by EKS/ECS services. Schema changes are versioned and backward-compatible; consumers deploy independently of producers.

## High availability and disaster recovery

Kafka tolerates broker loss; replication lag is monitored and alarmed. If the link fails, events buffer on-premises and catch up on recovery — size retention for the longest expected outage. Replay from retained topics rebuilds downstream state.

## Observability

Consumer lag, throughput, replication lag, DLQ depth and end-to-end event age on dashboards, with alerts before lag breaches SLOs.

## Security

TLS and SASL/mTLS for Kafka, ACLs per topic, private networking, IAM roles for AWS consumers, and secrets in a managed vault.

## Scaling

Add partitions and consumers in parallel (consumers beyond partition count idle); scale EKS/ECS on lag-based metrics. Load and capacity test the link as well as the services.

## Trade-offs

Keeping Kafka on-premises preserves data residency and existing investment, at the cost of operating hybrid connectivity and replication. Managed MSK reduces broker operations when migration is acceptable.
