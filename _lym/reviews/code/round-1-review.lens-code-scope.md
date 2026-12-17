```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It maps each change in the diff to the goal point it builds, and each goal point to the changes that build it.

**Goal points**, from the decision record's `## Goal` (the record has no `Added after Discussion` entries):

- **G1, D2 broker half.** The sixth request `sandbox` with typed fields only. It is admitted only for a placed task strand whose hub lists the target, judged by `sandboxhub.Permits` on the placed name. The prime, an orchestrator, a program sender, a peer in no pane and the caller's own hub are refused. The host runs the judge and the runner.
- **G2, D1 tented half.** `lym sandbox` in a tent sends the request to its own hub's daemon, prints the answer and exits with the child's status.
- **G3, D7 daemon half.** The daemon waits on each sandbox child and ends its live children at its stop. An exchange that passes the keep-warm cap after acceptance fails naming the row's read.
- **G4, D3 drift defer permit.** `callerBy`, `checkParentCaller` and the Amend and defer section of `driftcli/doc.go`.
- **G5.** The PATTERN-strand-broker change in `PATTERN.md` and `pattern/PATTERN-strand-broker.md`.
- **G6.** The `grants.yaml` header names the `lym sandbox` route.
- **G7.** The `creel.sandbox_hubs` text in `docs/overview.md` names `lym sandbox`.
- **G8, Exports.** strandbroker's sandbox verb, request and answer types and client method, called from sandboxcli's tented path. creelengine's broker verb constant, read by `IsBrokerVerb` and by strandbroker's handler.

**Per change: what it traces to**

- `strandbroker/request.go` (`VerbSandbox`, `SandboxRequest`, `SandboxFlag`, `SandboxAnswer`, the `Request.Sandbox` and `Answer.Sandbox` fields): G1, G8.
- `strandbroker/decidesandbox.go`, the `decide.go` switch, the `refusal.go` `RuleSandbox`, the `facts.go` `Facts.Sandbox` and `Action.Sandbox`: G1.
- `strandbroker/handler.go` (`brokerVerbOf`, the caller check before `ReadFacts`, `carryOut` taking ctx, `logSandboxServed`): G1 and G3. The `servedOutcome` extraction is forced by the second log function, which shares the git logger's outcome logic.
- `strandbroker/handlereffects.go` `runSandbox`: G1, G3.
- `strandbroker/client.go` `Client.Sandbox`: G8.
- `strandbroker/doc.go`: forced, a package doc made stale by G1.
- `creelengine/protocol.go` `VerbBrokerSandbox` and the `broker.go` `IsBrokerVerb` case: G8, G1.
- `creelengine` `Broker.Serve` taking ctx, `daemon.ctx` and `serveBroker` passing it: G3.
- `creelengine/brokercall.go` `afterAcceptWayForward` sandbox case: G3.
- `creelengine/doc.go`: forced by G3 and G8.
- `creelengine/server_test.go` and `strandbroker/client_test.go` `recordingBroker` signatures: forced by the `Serve` signature change.
- `sandboxhub/runner.go` (`Cancel` with SIGTERM, `WaitDelay`, `childStopGrace`): G3.
- `sandboxhub/judge.go` `readFacts` exported as `ReadFacts`: forced, because the broker reads the host facts for G1.
- `sandboxhub/doc.go`: forced by G1 and G3.
- `sandboxcli/cli.go` (`runThroughBroker`, `printAnswer`) and `sandboxcli/doc.go`: G2.
- `creelcli` rename of `GitBroker` to `BrokerClient`, with call sites in `hostrecords.go`, `brokerdial.go`, `doc.go`, `gitshim/testmain_test.go` and `gitshimcli/cli.go`. No goal point asks for it. I take it as forced: G2 makes `sandboxcli` call this constructor for a non-git request, so the old name became wrong. No `Pattern-Departure:` trailer is needed.
- `strandbroker/decide_test.go` sandbox rows, `client_test.go` sandbox subtest, `creelcli/smoke_broker_sandbox_test.go` and the `smoke_broker_test.go` subtest: tests forced by G1, G2 and G3, as the record's acceptance criteria name them.
- `PATTERN.md` and `pattern/PATTERN-strand-broker.md`: G5. The `PATTERN.md` line matches the declared text word for word.
- `grants.yaml` header: G6.
- `docs/overview.md` `creel.sandbox_hubs` paragraph: G7. The module-table rows for sandboxcli and strandbroker are forced docs.

**Per goal point: the changes that build it**

- **G1:** request.go, decidesandbox.go, decide.go, refusal.go, facts.go, handler.go, handlereffects.go, the `ReadFacts` export, the `IsBrokerVerb` case.
- **G2:** sandboxcli/cli.go and sandboxcli/doc.go, using `BrokerClient` and `Client.Sandbox`.
- **G3:** the `Serve` ctx and `daemon.ctx` in creelengine, the runner's `Cancel` and `WaitDelay`, `afterAcceptWayForward`.
- **G4:** none in the diff, and this is not a finding. `internal/driftcli/amend.go:113-163` already holds the permit at the merge base: `callerBy` sets the `RunMayWrite` read for `defer` alone, and `checkParentCaller` checks the chain and the parent first, asks the permit only after both refuse, and refuses a failed permit read naming its cause. `internal/driftcli/doc.go:51` states it. `git log` shows `amend.go`'s last change is f42e5fb, the merge base itself. The detached-driver environment rule of D7 is likewise already at the base, in `driveEnviron` at `internal/loomcli/drivewiring.go:537-551`. The change description's claim that this "landed with the host half" holds.
- **G5:** PATTERN.md and pattern/PATTERN-strand-broker.md.
- **G6:** grants.yaml.
- **G7:** docs/overview.md.
- **G8:** request.go, client.go, protocol.go, broker.go; the production caller is sandboxcli's `runThroughBroker`.

**Findings**

None. Every change traces to a goal point or is forced by one, and every goal point is built, by this diff or, for G4, by code already at the merge base.

The remaining question for the lenses that judge correctness, not scope: G3 asks the after-acceptance failure to name "the row's read". `internal/creelengine/brokercall.go:84-90` names the read for every row kind, because the client sees only the verb and not the row.

Tool calls: none. My context already held every file this lens needed.
