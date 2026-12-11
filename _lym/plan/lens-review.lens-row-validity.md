```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity, reviewing whether each planned test row can do what its card says and whether it is needed.

**BLOCKING, card 8 (`TestBrokerRunCmd_RecordsAResultForEveryEnd`, `loomCLI.brokerRunCmd`): the verb's RunE is never reached.**
- `lym loom broker-run` runs under loom's `PersistentPreRunE`, `loomCLI.resolvePersistentPreRun`.
- That pre-run exempts only `loom`, `checklist` and `pusher` (`internal/loomcli/cli.go:281`).
- Every other verb is armed through `c.arm(cwd, ...)`, and a failure calls `clihelp.Abort` (`cli.go:308-313`). The cwd may resolve to no hub, or to no loom run, which is the case for an ungated start or a `webster` target in the prime.
- In the test, `ExecuteIn(Command(), cwd, ...)` over a temp dir therefore aborts before RunE. No result is written and both rows fail.
- In production the runner's `Dir` is the target anchor, so every brokered kind without a loom run aborts the same way and leaves a run with no result.
- Card 8 names neither `internal/loomcli#loomCLI.resolvePersistentPreRun` as an Edit target nor an exemption for `RunnerVerb`. It also does not say how the `loom-step` kind gets the armed `c.spec` that `driverStep` reads (`drivewiring.go:422` passes `c.spec`).

**MEDIUM, card 8 (row "target worktree does not resolve"): the row stops at the tenter refusal, not the cause it claims.**
- `runBrokered` "refuses at once … when `tenting.Look()` finds no tenter".
- Under `go test`, `tenting.Look` uses `exec.LookPath(Program)` (`internal/tenting/tenting.go:303`), and no tenter is on the gate's PATH.
- Both rows then record the no-tenter error, and the assertion "error names the cause" cannot tell the unresolved-target branch apart.
- Fix: order the request read and target resolve before the tenter check, or make the tenter lookup a seam that the row fills.

**MEDIUM, card 2 (`TestStrandIdentityRecords` subtest): the claim "`Bindings` is exercised by that subtest's listing answer" is false.**
- `RemoveStrand` and `launchStrandLocked` never call `ListServerPanes` or `ServerPanes.Bindings` (`internal/reedengine/strand.go:895-950`).
- `Bindings`, the read that places every broker caller's pane, therefore has no reaching test. Placement guards scope, so this is critical.
- Fix: add an assertion that calls `ListServerPanes().Bindings()` against a fake `list-panes -a` answer, including a dead pane that must be left out.

**MEDIUM, card 2 (the `RemoveStrand` row): the fake tmux needs answers the card does not name.**
- `killStrandPanes` kills only panes it finds through `listWindowPanes` (`strand.go:836-845`), which the fake answers through `answerWindowPanes` (`faketmux_test.go:135`), not `encodeLivePanes`.
- Unless the fake lists `%2` (and `%9` for the mode-off half), `paneIDsInSession` drops both, nothing is killed, and the "kills `%2`, never `%9`" assertion passes or fails for the wrong reason.
- The card should name `answerWindowPanes` beside the `list-panes` answer that `recordPaneLocked` reads.

**MEDIUM, card 2 (the `RelaunchStrand` row): it cannot run at tier0 as written.**
- `RelaunchStrand` → `launchStrandLocked` runs reconcile, `createOwnWindowPaneLocked`, the memory cap, `set-option`, `select-pane` and `send-keys` (`spawn.go:86-168`).
- The launch-path tests that drive this are tier2 (`spawn_integration_test.go:36`, `:77`).
- `newCleanupEngine`'s fake answers only `display-message`, and the card lists no answers for the other verbs.
- Either the row names the full set of fake answers (window creation, pane listing with PIDs, `send-keys`), or it drops to asserting `recordPaneLocked`'s empty answer for a held, unbound strand directly.

**MEDIUM, card 10 (`TestEnsureCreelWhileTenting`): the "switch on" row likely cannot set the switch at tier0.**
- The card writes `shuttle.tenting` with `configengine.Set` over `fabricengine.ConfigDirs(prime)` for a bare temp-dir prime.
- `ConfigDirs` sets `Board` only when `fabriclayout.BoltDir(hub)` exists, and otherwise sets `NoBoard` (`internal/fabricengine/junctionnames.go:59-70`).
- Every existing beamcli test that writes config through `configengine.Set` is tier1 on a forged hub (`dobbydeps_integration_test.go:124`, `:924`; `dobbyintake_integration_test.go:48`).
- The card states neither that it creates the Bolt directory nor which layer it writes. The "switch off" row may also be met by a config read that fails rather than by the switch, so it would not fail if the switch check were wrong.
- Fix: create the Bolt dir in the temp hub and name the layer, or place the test at tier1 beside `dobbydeps_integration_test.go`. Also assert that the switch-off row returns no error.

**LOW, card 1 (`restoreRecordBindings` row): the own-anchor filter cannot be tested.**
- Its signature `restoreRecordBindings(strands, records, live)` takes no anchor, yet the Intent says it restores only records "worktree equal to its own anchor".
- That filter cannot live in the pure function, and no row checks that another worktree's record restores nothing.
- That is the guard against a tent swapping GUIDs across worktrees (D2's bound), so it is worth an anchor parameter and a row.

**LOW, card 6 (`TestDecide` row "an `end` … acts on `%2`, the only pane id the facts hold"):**
- The row cannot fail on the criterion it is cited for: with no reed.json value among the facts, no wrong code could pick a different pane.
- The criterion is held by card 2's reed subtest, so this row repeats nothing useful. Its claim to satisfy the criterion should point at card 2.

**LOW, card 7 (`Handler.Serve`): no test covers the handler's own wiring.**
- Untested pieces: the ancestry walk handed to `Place`, the `peer.Gone` poll after the reads, and the record-to-`Record` conversion. A defect in any of them misplaces a caller, and placement grants scope.
- `Place` and `Decide` are tested, but nothing covers the conversion or the order of the poll. A tier0 row driving `Serve` with a fake `Wire` is not possible because `Wire` returns concrete reed and shuttle types. This is noted as a gap, not a cheap fix.

Calls made beyond my context:
- grep of shuttleengine test names and loomcli's `PersistentPreRunE`, plus `checklist_test.go:1400-1440`: to confirm the card 3 test names exist and how loom verbs are pre-run.
- `cli.go:120-200` and `resolvePersistentPreRun`: to see whether a new loom verb is armed before RunE.
- `reedengine/strand.go:885-960` and `identity_test.go:60-139`: to see `RemoveStrand`'s kill path and the fixture card 2 extends.
- `tenter_test.go` rows and `killStrandPanes`: to check card 3's rows exist and that card 2's kill reads window panes.
- `fabricengine.ConfigDirs` and the beamcli `configengine.Set` uses: to check whether card 10's tier0 config write is feasible.
- `faketmux_test.go:60-111`: to see how the fake tmux answers calls no script covers, for card 2's relaunch row.
