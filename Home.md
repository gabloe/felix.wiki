# Felix

Engineering documentation for [Felix](https://github.com/gabloe/felix), generated from the [`docs/`](https://github.com/gabloe/felix/tree/main/docs) directory in the repository.

**This is not the user-facing documentation.** For getting started, client guides, deployment and configuration reference, see the published site: **https://gabloe.github.io/felix/**. This wiki covers the engineering design and investigation notes behind the code — the audience is someone reading or changing the implementation, not someone using it.

Every page here is generated from a file in `docs/` and says so at the bottom, with a link to that file. **The file in the repo is the source of truth.** If this page and the repo disagree, the repo is right, and this page is due for a refresh.

## Architecture & Design

What Felix is and how its pieces fit together.

- [Broker-internal forwarding protocol](Internal-Protocol)
- [Felix Architecture](Architecture)
- [Felix Wire Protocol (v1)](Wire-Protocol)
- [Felix semantics](Delivery-Semantics)
- [Felix – Comprehensive Design Document](Design)

## Storage & Replication

The append-only log, its on-disk format, and how records reach a majority.

- [Durable Storage](Durable-Storage)
- [Durable Storage Performance](Storage-Performance)
- [Felix Durable Segment Format (v2)](Storage-Format)
- [One core log, many semantics](Projections)
- [Plan: group-commit the cache write path](Cache-Put-Group-Commit-Plan)
- [Shard replication and leader failover](Replication-Design)
- [The cache is a projection over the log](Cache-On-Log)

## Control Plane & Cluster

Placement, Raft-backed metadata, and the harness used to test cluster behavior locally.

- [A formal model of one shard](Formal-Verification)
- [Control Plane + RAFT Plan (Draft)](Control-Plane)
- [Metadata Raft](Metadata-Raft-Design)
- [Subscribe routing: redirect, not proxy](Subscribe-Routing)
- [The Postgres the control plane requires](HA-Postgres)
- [The local cluster harness](Cluster-Test-Harness)

## Clients & Configuration

Talking to a broker or a cluster, and the knobs each side exposes.

- [Auth Design: OIDC Exchange + Felix Tokens](Authentication-And-Authorization)
- [Broker Config Examples](Broker-Configuration)
- [Client Config](Client-Configuration)
- [Running a client against a cluster](Multi-Node-Client)

## Security

Bootstrap, RBAC, and the internal-surface threat model.

- [Bootstrap security](Security-Bootstrap)
- [Panic and abort audit — broker data path](Security-Panic-Audit)
- [RBAC Model (Control Plane)](Security-RBAC)
- [Soak and resource-leak report — broker](Security-Soak-Report)
- [Threat model: the broker-internal surface](Threat-Model)

## Performance Investigations

Session-by-session records of what was measured, ruled out, and found.

- [Real-network performance suite](Perf-Real-Network)
- [Sharding investigation: keyed publishes, io_uring, and a ceiling that would not move](Perf-Investigation-Sharding-Ceiling)
- [The 0.4.0 performance matrix](Perf-Matrix-0.4.0)
- [Throughput investigation: why Felix is slower than raw QUIC](Perf-Investigation-Throughput)

## Explorations & History

Spikes, demo write-ups, and the original MVP plan.

- [A Kafka wire shim: what it would take, and what it would buy](Kafka-Shim-Spike)
- [Felix Demos](Demos)
- [Felix MVP To-Do List](MVP-History)
