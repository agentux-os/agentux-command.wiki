## Running locally

```sh
podman run -d --name pg -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:16
AGENTUX_COMMAND_DATABASE_URL='postgres://postgres:dev@localhost:5432/postgres?sslmode=disable' \
AGENTUX_COMMAND_PUBLIC_URL=http://localhost:8080 \
cargo run --bin agentux-command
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
cargo test
cargo clippy --all-targets -- -D warnings
```

`tests/end_to_end.rs` (Linux) runs agentux-core's real gateway, in front of an agentuxd with scripted agents, against Command: enrollment and instance pinning, the node's report, the command connection, an allowed and a held command, revocation. agentux-core is a test-only dependency pinned by commit; the protocol itself comes from the `auxp` crate in agentux-protocol, pinned to the same commit as agentux-core uses.

The PostgreSQL tests run when `AGENTUX_COMMAND_TEST_DATABASE_URL` points at a test database; without it they are skipped and the in-memory stores are still tested. `scripts/validate-bundle.mjs` checks the deploy bundle.

## The image

```sh
podman build -t agentux-command -f Containerfile .
```

CI builds it for amd64 and arm64 on every pull request; `main` publishes `:main` and `:sha-<12>`, a `vX.Y.Z` tag matching `Cargo.toml` publishes `:X.Y.Z` and `:latest`.
