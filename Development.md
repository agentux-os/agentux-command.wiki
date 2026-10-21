## Running locally

```sh
podman run -d --name pg -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:16
AGENTUX_COMMAND_DATABASE_URL='postgres://postgres:dev@localhost:5432/postgres?sslmode=disable' \
AGENTUX_COMMAND_PUBLIC_URL=http://localhost:8080 \
go run ./cmd/agentux-command
```

Then issue a token and enroll a node (an AgentUX machine, or agentux-core's `aux` on Linux):

```sh
curl -s -X POST localhost:8080/v1/enrollment-tokens -H 'Authorization: Bearer demo-leader' \
  -d '{"organizationId":"org-demo"}'
aux node enroll http://<this-host>:8080          # paste the token
systemctl --user enable --now agentux-gateway
curl -s localhost:8080/v1/nodes -H 'Authorization: Bearer demo-observer'
```

The fleet console in [agentux-apps](https://github.com/agentux-os/agentux-apps) (`apps/command`) is a UI for the same routes; it must be served from Command's origin (no CORS).

## Tests

```sh
go test ./...
```

The PostgreSQL tests run when `AGENTUX_COMMAND_TEST_DATABASE_URL` points at a test database; without it they are skipped and the in-memory stores are still tested. `scripts/validate-bundle.mjs` checks the deploy bundle.
