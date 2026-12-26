# Forge

> A distributed job orchestration and data ingestion pipeline with async I/O and multiprocessing workers

**Status:** under active development. See the [roadmap](docs/ROADMAP.md). Each feature below is checked off only once it's implemented and tested.

## Overview

- Forge is a multi-tenant job platform. Clients submit jobs over REST or stream large files over gRPC client streaming; uploads are resumable and land in S3-compatible storage (MinIO).
- Job state lives in Postgres. To avoid the dual-write problem, the job row and an outbox row are written in one transaction and a relay publishes the outbox to Kafka (Redpanda). Workers are idempotent, with dedup keys, retry topics with increasing delays, poison-message detection and a dead-letter queue.
- Workers split I/O from CPU: an asyncio stage fetches and streams data, and a process-pool stage does the CPU-heavy parsing and aggregation, handing off batches through shared memory / Arrow to avoid pickling costs. I benchmarked threads vs processes vs subinterpreters vs free-threaded Python.
- Jobs can be DAG workflows with saga-style compensation on failure, plus a cron scheduler that uses Postgres advisory locks for leader election. Progress streams to users over SSE and logs over WebSockets.
- Security and operations: JWT + RBAC, Postgres row-level security for tenant isolation, audit logs, per-tenant quotas, Helm on Kubernetes with KEDA autoscaling on consumer lag, and chaos tests that kill workers mid-job to prove nothing is lost or done twice.

## Architecture

```text
 clients --REST / gRPC client-stream--> [ Ingest API ] --chunks--> MinIO (S3)
                                              |
                          one transaction:  jobs row + outbox row  (Postgres)
                                              |
                                      [ Outbox relay ] --> Kafka / Redpanda topics
                                                             |  (+ retry-1m, retry-10m, DLQ)
                                   +-------------------------+----------------------+
                                   v                                                v
                      [ Worker pod: async fetch stage ]  ...           [ Worker pod ... ]
                        bounded asyncio.Queue
                                   v
                      [ ProcessPool transform stage ]  shared memory / Arrow batches
                                   |
                         results -> Postgres / MinIO,  progress events
                                   |
 clients <--SSE progress / WS log tail--  [ Status API ]

 [ Scheduler (leader via pg advisory lock) ]   [ KEDA: scale workers on consumer lag ]
```

## Concepts covered

| Concept | Where it shows up |
|---|---|
| Async I/O | Async consumers, streaming uploads, bounded queues between pipeline stages |
| Multiprocessing | CPU transforms in a process pool; shared memory / Arrow zero-copy hand-off |
| Multithreading | Threads vs processes vs subinterpreters vs free-threaded benchmark |
| APIs | REST jobs API, gRPC client streaming upload, SSE progress, WebSocket log tail |
| Queues | Kafka consumer groups, manual commits, retry topics, DLQ, transactional outbox |
| Security | JWT + RBAC, Postgres row-level security, audit log, presigned URL expiry, quotas |
| Scale | Partitioned topics, KEDA lag-based autoscaling, idempotency under redelivery |

## Tech stack

| Area | Choice |
|---|---|
| Language / runtime | Python 3.13+ (3.14 for InterpreterPoolExecutor and free-threaded benchmarks) |
| APIs | FastAPI (REST, SSE, WebSocket), gRPC client streaming |
| Messaging | Kafka API via Redpanda (aiokafka), retry topics, DLQ |
| Storage | PostgreSQL (SQLAlchemy async + Alembic), MinIO (S3) |
| Compute | ProcessPoolExecutor, multiprocessing.shared_memory, PyArrow |
| Deploy / perf | Docker, Helm, kind, KEDA, k6, chaos scripts |

## Scale journey

| Stage | What changes |
|---|---|
| v0 | One process with a Postgres table as the queue (SELECT ... FOR UPDATE SKIP LOCKED) |
| v1 | Kafka topics + transactional outbox; separate API and worker deployments |
| v2 | Split async I/O and CPU stages; process pools with shared memory |
| v3 | DAG workflows, sagas, leader-elected scheduler, retry tiers and DLQ |
| v4 | Kubernetes + KEDA autoscaling on lag; throughput and chaos tests |

## Feature checklist

- [ ] **Scaffold + job model**
- [ ] **Ingest + transactional outbox**
- [ ] **Workers I: reliable consumption**
- [ ] **Workers II: CPU-bound transforms**
- [ ] **Workflows: DAG, saga, scheduler**
- [ ] **Live status: SSE + WebSocket**
- [ ] **Security + multi-tenancy**
- [ ] **Kubernetes, autoscaling, chaos**

## Benchmarks

_Results will be published here with the hardware, commands and dates used._

## License

MIT
