## The problem it solves

An institution may run more than one Command server — one per team, a staging one, a test one on a laptop. Nodes must never be captured by the wrong one, and a server must never take another's nodes. So nodes are **never discovered or joined automatically**, and everything is bound to one **instance**.

## Instance id

Each server creates an id once (`cmd-<16 hex>`) and keeps it in its database. `GET /v1/instance` returns it. It does not change when the server restarts or moves to another address.

## Tokens

`POST /v1/enrollment-tokens` (capability `node.enroll`) issues tokens shaped `auxe1_<instanceId>_<64 hex>`:

- the instance is **in the token**, so a node can tell which server it is for before sending it anywhere;
- **single use**, **expiring** (24 h by default, 30 days at most);
- optionally for one `nodeName` only, and optionally `requireApproval`;
- shown once; only a hash is stored.

## Enrolling

On the node, `aux node enroll <url>` (or the wizard, or `aux provision`):

1. reads the instance from the token and compares it with `GET /v1/instance` at `<url>` — a mismatch stops here, **before the token is sent**;
2. `POST /v1/enroll` → the node's own credential `auxn1_<secret>`, its node id (unique on this server; a suffix is added when a host name is taken), its organization and the instance id;
3. saves them in `~/.config/agentux/node.json` (0600) — the node is now **pinned** to that instance.

## After enrolling

- The credential is bound to the node id and organization; messages for another node or organization are refused.
- With `requireApproval`, the node may only say hello until `POST /v1/nodes/{id}/approve`.
- `POST /v1/nodes/{id}/revoke` cuts it off at once.
- The pinned node checks the instance in every answer, in the `X-AgentUX-Command-Instance` header of the command connection and in each command's `commandInstanceId`, and refuses anything else. A gateway that meets another instance stops.

## Other ways in

- **Static tokens**: `AGENTUX_COMMAND_NODE_TOKENS=node-1=secret,…` still works for a fixed set of nodes.
- **Open nodes**: `AGENTUX_COMMAND_INSECURE_OPEN_NODES=1` accepts unauthenticated messages — development only. Nodes that are neither enrolled nor listed are otherwise refused.

## Fleets of VMs

Add `"provision": { "profile": "node", "user": "dev", "policy"?, "preferences"? }` to the token request and each token comes with a provision file for `aux provision`. Hand each VM its file (QEMU fw_cfg, an `AGENTUX` disk or the kernel command line) and it boots enrolled. The URL in the files is `AGENTUX_COMMAND_PUBLIC_URL`, or the address the request came to. See [Provisioning Virtual Machines](https://github.com/agentux-os/agentux-os/wiki/Provisioning-Virtual-Machines).
