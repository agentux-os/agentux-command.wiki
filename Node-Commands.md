## The command connection

Nodes **dial out** to Command, so nodes behind NAT or a firewall work and no node needs an open port or SSH. The gateway keeps a WebSocket to `GET /v1/protocol/connect?nodeId=<id>` (with its credential), reconnecting with backoff. Events still go over `POST /v1/protocol/messages`.

## Sending a command

```sh
curl -X POST https://command.example/v1/nodes/<nodeId>/commands \
  -H 'Authorization: Bearer demo-leader' -H 'Content-Type: application/json' \
  -d '{"method":"run.start","params":{"repository":"https://github.com/acme/app","prompt":"Fix the flaky test"}}'
```

`run.start` uses the node's registered project whose origin is `repository`, or clones it into `~/src` first; `roles` and `models` (role → harness, role → model) are optional.

Methods: `run.start`, `run.cancel`, `run.pause`, `run.resume`, `run.snapshot`, `request.resolve`, `bus.post`, `harness.list`, `harness.test`, `limits.clear`, `preferences.set`. (`run.pause` and `run.resume` are not implemented by nodes yet: they answer `-32601`.)

Command fills in the envelope (`commandId` when none is given, `commandInstanceId`, the organization) and waits for the node:

| Answer | Meaning |
|---|---|
| **200** | The node's `result` |
| **409** | The node holds it for local confirmation (`-32010`) or its policy denies it (`-32011`) |
| **502** | The node failed it (`-32012`) or another error |
| **503** | The node is not connected |
| **504** | No answer within 150 s |

Sending the same `commandId` again gets the first answer — retries are safe.

## Held commands

A command the node policy marks `confirm` waits on the node: the user sees it in the cockpit's **Remote control** (or `aux node pending`) and confirms or rejects it. The outcome comes back as a `command.completed` or `command.denied` event, visible in `GET /v1/nodes`.
