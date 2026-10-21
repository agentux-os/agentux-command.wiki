Operators authenticate with `Authorization: Bearer …`. Today only the demo tokens exist: `demo-leader` (`organization.read`, `approval.decide`, `node.command`, `node.enroll`) and `demo-observer` (`organization.read`). Nodes authenticate with their enrollment credential (`auxn1_…`) or a static token.

| Route | Caller | What it does |
|---|---|---|
| `GET /healthz` | anyone | Checks the database |
| `GET /v1/instance` | anyone | `{ instanceId }` — nodes compare it before enrolling |
| `POST /v1/enrollment-tokens` | `node.enroll` | Issue tokens: `{ organizationId, count?, nodeName?, ttlMinutes?, requireApproval?, provision? }` → tokens (shown once) and, with `provision`, a provision file per token |
| `POST /v1/enroll` | a node with a token | Redeem: `{ token, nodeName?, hostname? }` → `{ nodeId, credential, organizationId, instanceId }` |
| `GET /v1/enrollments` | `organization.read` | Every enrolled node, approved or not, revoked or not |
| `POST /v1/nodes/{id}/approve` | `node.enroll` | Let a node that needed approval past hello |
| `POST /v1/nodes/{id}/revoke` | `node.enroll` | Cut a node off and close its connection |
| `POST /v1/protocol/messages` | a node | AUXP messages: `node.hello`, `node.heartbeat`, events |
| `GET /v1/protocol/connect?nodeId=` | a node | The command connection (WebSocket); answers with `X-AgentUX-Command-Instance` |
| `GET /v1/nodes` | anyone (**not authenticated yet**) | Every node: version, heartbeat, capacity, agent CLIs, limits, runs, approvals, `connected` |
| `POST /v1/nodes/{id}/commands` | `node.command` | Send a command — see [[Node Commands\|Node-Commands]] |
| `GET /v1/office/projection?organizationId=` | `organization.read` | The Office read model |
| `POST /v1/approvals/{id}/resolve` | `approval.decide` | Decide an approval (needs an idempotency key; a retry replays the first decision) |

Errors are JSON `{ "error": "…" }`. A token from another Command instance is refused with **409**.
