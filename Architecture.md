```
operators / Office / fleet console ──HTTP──▶ agentux-command ◀──AUXP── node gateways (agentux-gateway)
                                                │
                                         PostgreSQL (Temporal, NATS, MinIO in the bundle)
```

## Packages

| Path | What it is |
|---|---|
| `cmd/agentux-command` | The server: reads its environment, connects to PostgreSQL, applies migrations, listens (`AGENTUX_COMMAND_ADDR`, default `:8080`) |
| `cmd/agentux-command-storage-report` | A read-only report of the event log's size and growth |
| `internal/server` | The HTTP handler: routes, capabilities, node authentication, enrollment, commands, the Office projection |
| `internal/enroll` | Instance id, enrollment tokens, node credentials, approval and revocation; `Memory` and `Postgres` stores |
| `internal/channel` | The WebSocket hub: one command connection per node, request/response by id, timeouts |
| `internal/nodes` | The node registry: last hello and heartbeat, harnesses, limits, runs, approvals, per-node sequence dedup |
| `internal/office` | The Office read model: append-only event log, per-node cursors, projection, approval idempotency; migrations in `migrations/` |
| `internal/protocol` | AUXP envelope types |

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
