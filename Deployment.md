The `deploy/` bundle runs everything as rootless Podman Quadlets — PostgreSQL, NATS, MinIO and Command — with no RPM and no change to `/usr`. Full runbook: [`deploy/README.md`](https://github.com/agentux-os/agentux-command/blob/main/deploy/README.md).

## Bootstrap

On a machine with the Command Server profile (which creates `/var/lib/agentux/command`):

1. Copy `deploy/config/command.env.example` to `/var/lib/agentux/command/command.env`, restrict it to root, and replace every placeholder.
2. Create the Podman secrets named in the Quadlet files:
   ```sh
   printf '%s' "$POSTGRES_PASSWORD"   | podman secret create agentux-command-postgres-password -
   printf '%s' "$MINIO_ROOT_USER"     | podman secret create agentux-command-minio-root-user -
   printf '%s' "$MINIO_ROOT_PASSWORD" | podman secret create agentux-command-minio-root-password -
   ```
3. Copy `deploy/quadlet/*` to `/etc/containers/systemd/`, pin the Command image (`ghcr.io/agentux-os/agentux-command`, built for amd64 and arm64) by digest.
4. `systemctl daemon-reload` and start the units in dependency order.

## Configuration

| Variable | Meaning |
|---|---|
| `AGENTUX_COMMAND_DATABASE_URL` | PostgreSQL (required; the password comes from the secret as `PGPASSWORD`) |
| `AGENTUX_COMMAND_ADDR` | Listen address (default `:8080`) |
| `AGENTUX_COMMAND_PUBLIC_URL` | The address nodes reach, written into provision files |
| `AGENTUX_COMMAND_NODE_TOKENS` | Static node tokens, `node-1=secret,…` (optional) |
| `AGENTUX_COMMAND_INSECURE_OPEN_NODES` | `1` accepts unauthenticated nodes — development only |

Command applies its migrations at startup and refuses to start without the database. `/healthz` checks it.

## Operations

- **Backups:** `pg_dump` before every upgrade; export NATS stream configuration; mirror MinIO. Test restores on a clean host.
- **Upgrades:** pin digests, one dependency at a time, check health, keep the previous digest for rollback.
- **Growth:** `agentux-command-storage-report` (`--detailed` for per-organization counts) reports the event log's size; never delete partitions — replay and audit depend on them.
- **Sizing:** the development baseline is 4 vCPU, 8 GiB RAM, 50 GiB. This bundle is not highly available.
- **TLS:** put Command behind a reverse proxy with TLS; nodes send credentials.
