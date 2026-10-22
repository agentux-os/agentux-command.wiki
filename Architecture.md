```
operators / Office / fleet console ──HTTP──▶ agentux-command ◀──AUXP── node gateways (agentux-gateway)
                                                │
                                         PostgreSQL (NATS, MinIO in the bundle)
```

## Packages

| Path | What it is |
|---|---|
| `src/bin/agentux-command.rs` | The server: reads its environment, connects to PostgreSQL (password from the URL or `PGPASSWORD`), applies migrations, listens (`AGENTUX_COMMAND_ADDR`, default `:8080`) |
| `src/bin/agentux-command-storage-report.rs` | A read-only report of the event log's size and growth |
| `src/server.rs` | The HTTP API (axum): routes, capabilities, node authentication, enrollment, commands, the Office projection |
| `src/enroll.rs` | Instance id, enrollment tokens, node credentials, approval and revocation; `Memory` and `Postgres` stores |
| `src/channel.rs` | The WebSocket hub: one command connection per node, request/response by `commandId`, cached answers |
| `src/nodes.rs` | The node registry: last hello and heartbeat, harnesses, limits, runs, approvals, per-node sequence dedup |
| `src/office/` | The Office read model: append-only event log, per-node cursors, projection, approval idempotency, the growth report |
| `src/protocol.rs` | AUXP message types and validation |
| `migrations/` | The SQL migrations, embedded in the binary and applied at startup |

## What is durable

| State | Where |
|---|---|
| Instance id, enrollment tokens (hashes), node credentials (hashes), approval and revocation | PostgreSQL (`002_node_enrollment.sql`) |
| Office events, cursors, projection, approval decisions | PostgreSQL (`001_office_store.sql`), event table hash-partitioned by organization |
| Node registry (telemetry), open command connections | **Memory**: rebuilt from the nodes' next hello and events after a restart |

Event append, cursor advance and projection update are one transaction. Events are applied once per node sequence; duplicates are ignored. The event log is retained indefinitely.

## Boundaries

- Command does not own worktrees or ACP sessions, and does not require AgentUX OS on every node.
- The Office view is a projection, not the source of truth.
- A node can refuse anything: its `/etc/agentux/node-policy.yaml` allows, holds for local confirmation or denies each method.

## Workflows

Command's own workflows (missions, waits for approvals, retries, schedules) are state machines in PostgreSQL with a transactional outbox; NATS only delivers — waking workers, live views, routing commands between replicas — and comes in once Command runs as several replicas. There is no Temporal. See [ADR 0020](https://github.com/agentux-os/agentux/blob/main/docs/adr/0020-command-workflows-without-temporal.md).
