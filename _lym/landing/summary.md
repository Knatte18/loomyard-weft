# Carry `lym sandbox` from a tent through the strand broker

A tented run session can now drive a sandbox hub, one that its own hub lists in `creel.sandbox_hubs`.
Before this change `lym sandbox` refused inside a tent.
It now sends its typed request to its own hub's creel daemon as the broker's sixth request, `sandbox`.
The daemon places the caller by its pane's identity record, judges the row with `internal/sandboxhub`'s table
and runs it on the host.
The verb prints the child's standard output and standard error and exits with the child's status.
Outside a tent the verb behaves as before.

## What changes

- `internal/strandbroker` gains the `sandbox` verb.
  - `SandboxRequest` carries the target's shortname, the row's verb path, the slug, the payload
    and the declared flags' values, and no argv, environment, directory or key.
  - `SandboxAnswer` carries the exit status and the two outputs, each cut at `sandboxhub.OutputCap`.
  - `Client.Sandbox` sends the request, and `decidesandbox.go` holds the caller check and the decision.
  - The handler reads the target hub's facts with the newly exported `sandboxhub.ReadFacts`,
    only after the caller check has passed.
  - Each sandbox request leaves one Warn line in the daemon's log, as a git request does.
- `internal/creelengine` adds `VerbBrokerSandbox`, and `Broker.Serve` now takes the daemon's run context.
  A sandbox exchange that passes the keep-warm cap after the daemon accepted it names the row's read
  to check before a retry.
- `sandboxhub.Run` sends its child SIGTERM when its context ends, kills it after a 10 s grace period and waits on it.
  So a stopping daemon ends its live sandbox children and waits for them.
  The call then answers an error instead of the child's status,
  and for a write row the error says to read before a retry.
- `creelcli.GitBroker` is renamed `BrokerClient`, since it now serves the git and the sandbox requests.
- `PATTERN-strand-broker`, the header of `grants.yaml` and `docs/overview.md` describe the new route.

## Design decisions

- **Who may send it.** Only a task strand placed outside the prime.
  An orchestrator and a strand of the prime are refused with the `caller` rule, before the target hub is read.
  A program sender and a non-Linux daemon are refused as for every other broker verb,
  and a peer in no pane is refused by placement.
  The permit is judged on the placed name, so the strand name the tented process holds plays no part.
- **Refusal shape.** A refusal from the judge becomes a broker refusal with the new `sandbox` rule.
  It is split at its last `; way forward: `, so the broker's way forward is the judge's own.
- **Dropped connection.** A sandbox child keeps running when the caller's connection drops,
  so a write it started may land.

## Tests

- `TestDecide` gains `sandbox` rows for served requests, the argv built from the row, and the refused callers
  and targets.
  A peer in no pane and a non-orchestrator strand of the prime have no `sandbox` row of their own.
- `TestClient_SpeaksTheBrokerVerbs` covers the request and its answer, and `TestChildStatus` how a child's end is read.
- `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` gains a second hub, which the first lists.
  A tented `lym sandbox` writes and reads its board, passes `drift defer`'s caller check and prints a records file.
  Records reads that leave their roots are refused, and so is a confined read of the second hub's prime.

## To check by hand

- In `internal/creelcli/smoke_broker_sandbox_test.go` the sandbox run has no run status,
  so `drift defer` is shown to pass its caller check only.
  A deferral of a run with Drift rows is not exercised.
- `sandboxhub.Run` (`internal/sandboxhub/runner.go`), on a child ended by the daemon's stop being reported as a re-run:
  for a write row the error already says to check with the row's read before a retry.
  It gives `board get` or `tender status` as examples;
  check that these are enough for the `config`, `drift defer` and `loom resume` rows.
- `docs/overview.md`, on the broker verb lists missing `broker-sandbox`:
  the `internal/creelengine` module row and the creel paragraph now both name it, so a glance confirms it.

## Merge danger

**Door:** two-way
**Blast radius:** creel
