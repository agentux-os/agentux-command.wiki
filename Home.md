**AgentUX Command** is the remote control plane: one server that many AgentUX nodes report to and take commands from. It is a Rust HTTP/WebSocket service (axum, tokio-postgres) backed by PostgreSQL, deployed as rootless Podman Quadlets on a machine with the Command Server profile.

Command **never** runs agents and never touches a node's database or socket. Each node's `agentuxd` stays the authority for its runs; Command speaks to the node's gateway over [AUXP](https://github.com/agentux-os/agentux-protocol), and the node's policy decides what it accepts.

For using it, see [AgentUX Command](https://github.com/agentux-os/agentux-os/wiki/AgentUX-Command) and [Enrolling Nodes](https://github.com/agentux-os/agentux-os/wiki/Enrolling-Nodes) in the AgentUX wiki. This wiki is for running and changing the server.

| | |
|---|---|
| [[Architecture]] | Packages, stores, what is durable and what is in memory |
| [[HTTP API\|HTTP-API]] | Every route, who may call it and what it answers |
| [[Enrollment and Instances\|Enrollment-and-Instances]] | Instance ids, tokens, credentials, approval, revocation — and why two servers never take each other's nodes |
| [[Node Commands\|Node-Commands]] | The command connection and sending a node a command |
| [[Deployment]] | The Quadlet bundle, configuration, secrets, backups, upgrades |
| [[Development]] | Running it locally, tests |

> **Status:** operator authentication is still the demo bearer tokens (`demo-leader`, `demo-observer`); organization sessions are tracked in [#13](https://github.com/agentux-os/agentux-command/issues/13). Don't expose a Command server to an untrusted network yet.
