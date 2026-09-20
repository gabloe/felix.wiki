**[Home](Home)**

**Architecture & Design**
- [Broker-internal forwarding protocol](Internal-Protocol)
- [Felix Architecture](Architecture)
- [Felix Wire Protocol (v1)](Wire-Protocol)
- [Felix semantics](Delivery-Semantics)
- [Felix – Comprehensive Design Document](Design)

**Storage & Replication**
- [Durable Storage](Durable-Storage)
- [Durable Storage Performance](Storage-Performance)
- [Felix Durable Segment Format (v2)](Storage-Format)
- [One core log, many semantics](Projections)
- [Plan: group-commit the cache write path](Cache-Put-Group-Commit-Plan)
- [Shard replication and leader failover](Replication-Design)
- [The cache is a projection over the log](Cache-On-Log)

**Control Plane & Cluster**
- [A formal model of one shard](Formal-Verification)
- [Control Plane + RAFT Plan (Draft)](Control-Plane)
- [Metadata Raft](Metadata-Raft-Design)
- [Subscribe routing: redirect, not proxy](Subscribe-Routing)
- [The Postgres the control plane requires](HA-Postgres)
- [The local cluster harness](Cluster-Test-Harness)

**Clients & Configuration**
- [Auth Design: OIDC Exchange + Felix Tokens](Authentication-And-Authorization)
- [Broker Config Examples](Broker-Configuration)
- [Client Config](Client-Configuration)
- [Running a client against a cluster](Multi-Node-Client)

**Security**
- [Bootstrap security](Security-Bootstrap)
- [Panic and abort audit — broker data path](Security-Panic-Audit)
- [RBAC Model (Control Plane)](Security-RBAC)
- [Soak and resource-leak report — broker](Security-Soak-Report)
- [Threat model: the broker-internal surface](Threat-Model)

**Performance Investigations**
- [Real-network performance suite](Perf-Real-Network)
- [Sharding investigation: keyed publishes, io_uring, and a ceiling that would not move](Perf-Investigation-Sharding-Ceiling)
- [The 0.4.0 performance matrix](Perf-Matrix-0.4.0)
- [Throughput investigation: why Felix is slower than raw QUIC](Perf-Investigation-Throughput)

**Explorations & History**
- [A Kafka wire shim: what it would take, and what it would buy](Kafka-Shim-Spike)
- [Felix Demos](Demos)
- [Felix MVP To-Do List](MVP-History)
