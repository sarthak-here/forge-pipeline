# Forge roadmap

Built during days 21-28 of a 30-day build. Every day ends with a push.

## Day 21: Scaffold + job model

_Learn: Job state machines, idempotency keys, migrations_

- [ ] `chore: scaffold project with uv, ruff, mypy, pytest and CI`
- [ ] `feat(db): Postgres schema for jobs, steps and outbox with Alembic`
- [ ] `feat(api): REST job submission with idempotency keys`
- [ ] `feat(api): job status and listing endpoints`

## Day 22: Ingest + transactional outbox

_Learn: Dual-write problem, multipart uploads, client streaming_

- [ ] `feat(ingest): resumable chunked uploads to MinIO with presigned URLs`
- [ ] `feat(ingest): gRPC client-streaming upload`
- [ ] `feat(outbox): transactional outbox relay to Redpanda`
- [ ] `test: outbox and upload integration tests`

## Day 23: Workers I: reliable consumption

_Learn: Consumer groups, offsets, rebalances, idempotent processing_

- [ ] `feat(worker): async consumer with manual commits and dedup keys`
- [ ] `feat(worker): tiered retry topics, poison-message detection and DLQ`
- [ ] `feat(worker): graceful shutdown and rebalance handling`
- [ ] `test: redelivery and idempotency tests`

## Day 24: Workers II: CPU-bound transforms

_Learn: GIL, pickling cost, shared memory, subinterpreters, free-threading_

- [ ] `feat(compute): process-pool transform stage for parsing and aggregation`
- [ ] `perf: shared memory / Arrow hand-off between processes`
- [ ] `perf: benchmark threads vs processes vs subinterpreters vs free-threaded`
- [ ] `docs(adr): pipeline concurrency model`

## Day 25: Workflows: DAG, saga, scheduler

_Learn: Saga vs 2PC, compensation, leader election, fencing_

- [ ] `feat(dag): DAG workflow definitions with step dependencies`
- [ ] `feat(saga): compensating actions on step failure`
- [ ] `feat(scheduler): cron scheduler with Postgres advisory-lock leader election`
- [ ] `test: workflow failure and compensation tests`

## Day 26: Live status: SSE + WebSocket

_Learn: Push vs poll, LISTEN/NOTIFY, cancellation propagation_

- [ ] `feat(sse): live job progress stream`
- [ ] `feat(ws): WebSocket log tailing with backpressure`
- [ ] `feat(api): job cancellation propagated to workers`

## Day 27: Security + multi-tenancy

_Learn: RBAC, row-level security, audit trails, noisy neighbours_

- [ ] `feat(auth): JWT auth with tenant-scoped RBAC`
- [ ] `feat(tenancy): Postgres row-level security for tenant isolation`
- [ ] `feat(security): audit log and short-lived presigned URLs`
- [ ] `feat(ratelimit): per-tenant job and queue quotas`

## Day 28: Kubernetes, autoscaling, chaos

_Learn: Helm, KEDA, lag-based scaling, chaos testing_

- [ ] `feat(deploy): Dockerfiles and Helm chart for a kind cluster`
- [ ] `feat(deploy): KEDA autoscaling on consumer lag`
- [ ] `perf: throughput test and kill-worker-mid-job chaos test`
- [ ] `docs: README, ADRs and results`

## Stretch goals

- [ ] Web dashboard for jobs
- [ ] Exactly-once Kafka transactions
- [ ] Pluggable transform SDK
