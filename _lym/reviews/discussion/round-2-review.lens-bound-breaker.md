```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked the record's bounds and its claims about existing code.

**Claims attacked**
1. D5: `CreelGeometry` derives all daemon state from the hub path, so steps on one hub can share its daemon. **Broken.**
2. D5: the pair-scoped steps can share one hub and daemon if each runs on pair slugs of its own. **Broken.**
3. D5: the steps that break hub-level state are the malformed journal, the removed shortname and the daemon log; the plan finds any others. **Broken.** The no-daemon steps are missed, and the search for the rest is handed to the plan.
4. D3: the skip cases pin "the writers' own" branch, as in `SetOwners` and `commitBoardWriteAndPush`. **Broken** for the skip-push case.
5. D3: the skip rows can run serially inside D5's writer flows. **Held, with a cost the record doesn't state.** `t.Setenv` panics under any parallel ancestor, so the flow's top level must stay serial.
6. D7: each capped directory keeps at least one builder call site after the cut. **Held.** boardengine keeps its flows. boardcli keeps sites in `accountlisting_integration_test.go`, `open_linux_integration_test.go` and `triagestart_integration_test.go`, whose tests D5 keeps. creelcli keeps sites in `cli_test.go` and the broker smoke files.
7. D7: `boardtest` has no builder call site once its `TestSync` merges. **Held.** Its only site is `boardtest/sync_test.go`. `bench_cli_test.go` runs git through `exec.Command`, which the scan does not count.
8. D7's bound: the uncounted git paths are `boardkit.InstallReplay`, the `fabricengine` calls and `TestCLI`'s git, and D8's tier1 figure and the cost baselines bound them. **Partly broken.** The list misses some paths, and D8's figure guards nothing after landing.
9. D4: every creelcli test file is `package creelcli`. **Held**, all 17 files.
10. D4: the smoke helpers that `smoke_llm_test.go` uses stay unchanged, and "the two `internal/creelcli` rigs" go. **Broken.** The record never names the two rigs, and one likely candidate is held unchanged.
11. D4: boardengine's flows live in its external test package and go through the exported API. **Held only with `export_test.go` additions the record doesn't mention.**
12. D3: the families exist where the record says and the folds are already pure. **Held.** All of these exist at the cited sites: `holdwrite.go:66-80`, `sync.go:133`, `settleOwedPush`, `afterOwnerPush`, `Registry.Check`/`apply`, `FabricReplay.Apply` with its tier0 test, `loopWait`, `operatorMentions.due`, `PruneThreads` with `TestChannelMap`, the boardcli refuse and intake functions, and `bridgeReader`/`relayStart`/`RunRelay`. `claimFor` has no branch.
13. D9: the known holders exist where the record names them. **Held.** The tenting tests that PATTERN-tent-exits and PATTERN-agent-addressing name are in `internal/creelengine/tenting_test.go`. The other holders those backgrounds name sit outside the scoped packages.

**Findings**

- **BLOCKING · design · `decision-record.md#D5`**
  Summary: D5 lets the pair-scoped steps share one daemon, but a daemon also carries state that does not come from the hub path, and the steps assert that state literally.
  Evidence:
  - Every `newRig` gives its rig its own fake delivery, daemon clock, client clock, Slack bridge and registry, and replaces the package-global `seam` (`internal/creelcli/cli_test.go:361-385`). `startDaemon` hands `Delivery`, `Clock`, `Bridge` and `ParentReceiver(r.parentLive)` to `creelengine.Run` at start (`cli_test.go:411-441`).
  - The steps assert journal ids from a hub-wide sequence (`creelengine/fold.go:318`, `maxID++`). Examples: `hookLine(1, …)` and `log --id 1` (`cli_test.go:1452-1455`), and `hookLine(1)`/`hookLine(2)` (`cli_test.go:1522`); 26 such literals in all.
  - Steps count and advance the shared daemon clock (`AwaitWaitsWhere`, `sweepStep`; about 60 uses) and set fake delivery state (`SetTurn`, `SetStrands`; `cli_test.go:1468`, `1496`).
  - `post --parent` asserts that the log holds no posted event (`cli_test.go:796`). The tented step sets `parentLive` before it starts its daemon (`cli_test.go:833-834`).
  - Pair slugs separate none of this.
  Counterexample: put the hook-wait ring step after any posting step on the shared daemon. Its mail gets id N&gt;1, so `hookLine(1, alpha, "mail")` and `log --id 1` fail.

- **BLOCKING · design · `decision-record.md#D5`**
  Summary: some steps need a hub with no daemon, so they cannot share a hub whose daemon is running. D5 leaves the search for such steps to the plan: "The plan reads each subtest's setup to find any other step that changes hub-level state". That is a deferred research question.
  Evidence:
  - "a verb with no daemon fails after the capped retries naming the socket" (`cli_test.go:744-753`) and "hook-wait with no daemon to reach exits 0" (`cli_test.go:1481-1491`) both need no daemon on the hub's socket.
  - Both `post --parent` steps call `hubforge.AddPairWith(t, r.hub, "b", …)` (`cli_test.go:780`, `823`), so the same slug collides on one hub.
  - The run-relay step holds the dobby lock on the hub's prime (`cli_test.go:864-873`).
  - The spawned-daemon reap step builds its own rig (`cli_test.go:1972`).
  - D5 and its criterion name none of these.

- **MEDIUM · consistency · `decision-record.md#D3`**
  Summary: D3 says the skip cases pin the branches in `SetOwners` and `commitBoardWriteAndPush`. In fact the skip-push case, `SetStatusPushed`, goes through `Board.writePushed`'s own `b.skipGit || b.skipPush` branch (`internal/boardengine/board.go:487`), and neither case reaches `commitBoardWriteAndPush`.
  Evidence: `statuspushed_integration_test.go:212-227`; `board.go:435-436` and `487-489`. `commitBoardWriteAndPush` is called only from the hold and registry writers (`holdwrite.go:89`, `188`, `222`, `254`; `registrysetter.go:160`).
  Counterexample: a plan that puts the skip-push row into D5's concurrent-writer flow over the hold and registry writers leaves `writePushed`'s skip branch with no holder. D8's map would still list it as held.

- **MEDIUM · consistency · `decision-record.md#D4`**
  Summary: D4 says "the two `internal/creelcli` rigs" go, but never names them. The builders there are `rig`/`newRig`/`newHookRig` (`cli_test.go:182`, `361`), `smokeHub`/`newSmokeHub` (`smoke_helpers_test.go:49`) and `brokerHub`/`newBrokerHub` (`smoke_broker_test.go:121`), plus `newStubbedDelivery` (`delivery_test.go:187`).
  Evidence: the same Decision keeps `newSmokeHub` unchanged, since tier3 `smoke_llm_test.go:35` and `427` use it. `brokerHub` wraps `smokeHub` with a built binary and tmux at tier2 (`smoke_broker_test.go:146-158`), while `rig` is an in-process tier1 daemon over fakes.
  Counterexample: read as `rig` plus `smokeHub`, D4 contradicts itself. Read as `rig` plus `brokerHub`, one rig must serve two tiers and two process shapes, and the record settles neither.

- **LOW · design · `decision-record.md#D7`**
  Summary: D7's bound lists particular uncounted git paths, not the whole class, and misses some. D8's tier1 figure is a one-time measurement, not a standing guard, so after landing only the baselines bound these paths.
  Missed paths:
  - `gitexec.RunGit` in `boardengine/sync_integration_test.go:72`, `131`, `288`.
  - Raw `exec.Command("git", …)` in `boardcli/verbs_test.go:684`, which is outside `TestCLI`.
  - The built lym binary that `boardcli/open_linux_integration_test.go:46` and `90` run.
  - The tier2 broker smoke's built binary (`creelcli/smoke_broker_test.go:146`). D8's tier1 figure never sees its git.

- **LOW · design · `decision-record.md#D3`**
  Summary: putting the `t.Setenv` skip rows inside D5's writer flow means the flow's top-level test cannot call `t.Parallel`. Today's writer tests do (`statuspushed_integration_test.go:64`, `107`, `155`). The record says only that "those rows run serially", so the cost of serializing the whole flow goes unstated. Go's `t.Setenv` panics under a parallel ancestor.

Tool calls: none. Everything came from the inherited context.
