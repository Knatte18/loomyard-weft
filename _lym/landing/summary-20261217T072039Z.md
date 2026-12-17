# Carry `lym sandbox` from a tent through the strand broker

A tented run session can now drive a sandbox hub with `lym sandbox`.
A sandbox hub is one that its own hub lists in `creel.sandbox_hubs`.
Inside a tent the verb sends its typed request to its own hub's creel daemon as the broker's sixth request, `sandbox`.
The daemon places the caller by its pane's identity record, judges the row with `internal/sandboxhub`'s table and runs it on the host.
The verb prints the child's standard output and standard error and exits with the child's status.
Outside a tent the verb behaves as it did before.

## What changes

- `internal/strandbroker` gains the `sandbox` verb and its types.
  - `SandboxRequest` carries the target's shortname, the row's verb path, the slug, the payload and the declared flags' values.
    It carries no argv, environment, directory or key.
  - `SandboxAnswer` carries the exit status and the two outputs, each cut at `sandboxhub.OutputCap`.
  - `Client.Sandbox` sends the request.
  - `decidesandbox.go` holds the caller check and the decision.
  - The handler reads the host facts with `sandboxhub.ReadFacts` (newly exported), and only after the caller check has passed.
  - The handler runs the admitted row with `sandboxhub.Run` and logs one Warn line per sandbox request, as it already does for git.
- `internal/creelengine` adds `VerbBrokerSandbox`, and `IsBrokerVerb` accepts it.
  - `Broker.Serve` now takes the daemon's run context. The daemon already waits for every call in flight before it exits.
  - A sandbox exchange that passes the keep-warm cap after the daemon accepted it names the row's read to check before a retry.
    That read is `board get` or `board list`, `config <module> --resolved`, `tender status`, `drift status <slug>` or `loom status <slug>`.
- `sandboxhub.Run` sends its child SIGTERM when its context ends. It kills the child after a 10 s grace period and waits on it.
  So a daemon that stops ends its live sandbox children and waits for them.
- `internal/sandboxcli` sends the request through `creelcli.BrokerClient` inside a tent.
  Before this change it refused there.
- `creelcli.GitBroker` is renamed `BrokerClient`, since it now serves both the git and the sandbox requests.
- `PATTERN-strand-broker` covers a tent reaching a sandbox hub, in its `PATTERN.md` entry and a new section of its background.
  The agent policy's header in `grants.yaml` names the `lym sandbox` route.
  `docs/overview.md` names `lym sandbox` in its `creel.sandbox_hubs` text and in its module table.

## Design decisions

- **Who may send it.** Only a task strand placed outside the prime may send the request.
  An orchestrator and a strand of the prime are refused with the `caller` rule, before anything of the target hub is read.
  A program sender and a non-Linux daemon are refused as for every other broker verb.
  A peer in no pane is refused by placement, which runs before every verb.
  `TestDecide`'s existing placement rows cover that case, so no separate sandbox row repeats it.
  The judge decides the permit on the placed name, so the strand name the tent holds plays no part.
- **Refusal shape.** A refusal from the judge becomes a broker refusal with the new `sandbox` rule.
  It is split at its last `; way forward: `, so the broker's way forward is the judge's own.
- **Drift defer's caller check.** This check, D3 in the design, landed with the host half and is unchanged here.
  It checks the run's own parent chain first and asks `sandboxhub.RunMayWrite` only for a caller that check refuses.

## Tests

- `TestDecide` gains `sandbox` rows:
  - a served write;
  - a slug that the row's verb takes, which follows the `--`;
  - a slug that only selects the worktree and stays out of the argv;
  - refusals for the prime orch, a task orch, a program, the caller's own hub, an unlisted hub and a request with no row.
- `TestClient_SpeaksTheBrokerVerbs` gains a subtest for the sandbox request and its answer.
- The tmux-tier `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` gains a second hub, which the first lists, as its last subtest. A tented `lym sandbox`:
  - writes the sandbox's board and reads it back;
  - passes `drift defer`'s caller check;
  - prints a task's records file.

  The subtest also checks that the records reads refuse a `..` path, a link out of `_lym`, a log link to `../reed.json`, and `_lym` replaced by a link.
  Last, it checks that a confined read of the sandbox's prime fails.

## To check by hand

- The smoke test's sandbox subtest rests on fixture facts that only a run proves.
  - It moves TMPDIR for one `t.TempDir()` call so the sandbox hub lies outside the tent's readable root.
  - It writes the machine record of both hubs.
  - It runs a confined `cat` under the pair's real tenter.
  - For `drift defer` it asserts only that the caller check passes, since the seeded run has no real drift state.
- A sandbox child keeps running when the caller's connection drops, so a write it started lands.

## Merge danger

**Door:** two-way
**Blast radius:** creel
