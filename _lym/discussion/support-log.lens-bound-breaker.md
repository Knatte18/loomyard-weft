```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's claims and bounds, using the code where my context lacked it.

**Findings**

1. **MEDIUM. D2 and Scope ("tmuxrec … not changed", "decides exactly what the inline code decided"): the record does not limit the tmux call sequence.**
   - `internal/testkit/tmuxrec` replays real reed code through `reedengine.NewOver`. Its scenarios call shuttle's `StartSession`, `StopStrand`, `PasteSubmit`, `Status` and `ListServerPanes`. Those reach `AddStrand` (and so `strandNameLocked`), the generation classification on boot and the status reads.
   - Replay "answers only what was recorded; a call with no recorded answer fails". Several other packages' tests use tmuxrec too: kwinplace, landingshed, loomcli, battencli and tendercli.
   - Counterexample: suppose D2 lifts `classifyRecordedSessionLocked` (`generation.go:201`) or `strandNameLocked` (`strand.go:231`) into "a function of values already read". If that reads every probe up front, it adds or reorders a tmux call that today's branch makes only sometimes.
   - The same decision still holds, but every replay that reaches it fails. Re-recording needs a tier2 `-tmuxrec.write` run, which writes only on the machine holding the directory. The record puts that out of scope.
   - Fix: D2 states that each verb's tmux call sequence stays as it is, with the same reads in the same order and no added probe. The tmuxrec tier0 replay is named as the check, and an acceptance bullet covers it.

2. **MEDIUM. D8: a later `measured` time does not show which tree was measured.**
   - `package_costs.latest` is hub-wide. The current reedcli tier2 latest is host septim at 15:03, which is a farm run of some worktree.
   - Counterexample: another worktree, or main's Finalize, runs `./internal/reedcli` after the head commit. Its `latest` then passes "measured later than the head commit" but shows the old tests.
   - The rubric's "prescribed measurement with no proof it reaches the changed path" applies.
   - Fix: take the after figures from the cost line of the run's own `lym gate test` output, or from a verb that keys the record to the run. Alternatively, cross-check that the test count or the tmux_servers drop matches the new flows.

3. **MEDIUM. D4 (reedcli rig): one rig both registers tmux keys and serves the tier1 flow.**
   - D4 gives the reedcli rig "one hub-and-server start, `hubforge.CopyHub` and then `tmuxkit.KillOnCleanup`". D6 adds a tier1 window flow over a hub in the same package.
   - PATTERN-test-isolation says the registration "never sits in a helper a `tier1` test calls, since that would start a server in tier 1". `KillOnCleanup` pre-starts a server.
   - Support files are not scanned by tier-purity, so nothing mechanical catches a tier1 flow that calls the shared start.
   - Fix: D4 states that the tier1 flow takes `hubforge.CopyHub` directly, and the hub-and-server start is called only from tier2 flows.

4. **LOW. D4 against D7 and Acceptance: the record contradicts itself on unused helpers.**
   - D4 has the tier0 tests keep `fakeTmux` "together with its unused helpers".
   - D7 deletes "Helpers and fixtures nothing uses after the cut", and Acceptance says "No helper or fixture is left unused".
   - Fix: drop "together with its unused helpers" from D4.

5. **LOW. D7: the remove-last-strand deletion rests on a test D5 may fold away.**
   - D7's cross-layer deletion of `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` relies on reedengine's `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds`, which its comment names as the tmux cover.
   - That test is in `contract_integration_test.go` but is not one of the three tests D5 keeps by name, so it may fold or go.
   - Deleting the Windows test also removes the only psmux run of remove-then-add. Its comment says the behaviour is not backend-specific, so this is acceptable, but D7 should say it.
   - Fix: D5 or D7 names the sole-strand removal as a kept subtest of family 1, and states that the psmux run is given up.

6. **LOW. D6 tier1: `TestSmokeSwitchDeclinesStencilSeedPass` is not covered.**
   - It is a tier1 test that runs the real binary, and no tier1 flow takes it in.
   - It is the biggest single-binary cost in reedcli's tier1 apart from the hub copies.
   - Fix: D6 folds it into the window flow, or D7 deletes it with its reason. It asserts only that stderr stays empty.

**Claims attacked**
- D1, rules already reachable at tier0 in place: held, given the inventory's `plan*` functions.
- D2, extraction keeps the decision: broken on the call sequence (finding 1).
- D4, `PackageServer` only when no server is killed and the whole session set is not asserted: held, since the record defers to the socket-files rules.
- D4, one rig per package across tiers: broken for tier1 (finding 3).
- D4 against D7, unused helpers: contradiction (finding 4).
- D5, the three contract tests keep their names and `doc.go` stays true: held.
- D6, the family replacement lists: held, except the switchseed test (finding 6).
- D7, the cross-layer remove-last-strand deletion: weak (finding 5).
- D7, the critical past faults listed: held, and each maps to a family.
- D8, before figures: held, matching `package_costs`.
- D8, freshness proof: broken (finding 2).
- D8, a single-package tier2 run is allowed: held, since the refusal is only for no package.
- Constraint, no baseline raise is expected: held. Folding into shared-server flows lowers the counts.
- Constraint, `lifecycle.go` ratchet and the 1000-line cap: held. Extraction moves code out.
- Constraint, the `tiersleep` and `cwdmutation` guard entries: held. `barpush_test.go` is kept, and `cli_integration_test.go`'s fold is covered by "updates or drops its entry".
- Constraint, reedengine tier1 git calls are zero: held. The `slacktoggle` tier1 test spawns no git.

**Tool calls**
- Grepped tmuxrec recordings and reed's Locked function locations, because my context lacked which reed calls the recordings hold.
- Read `internal/reedcli/smoke_lifecycle_windows_test.go`'s head and tmuxrec scenario entry points, because my context lacked the Windows test's premise and how the scenarios reach reed.
- Grepped tmuxrec scenario verbs again with a corrected pattern, because the first grep's pattern missed.
- Read the head of the `session-start-stop.json` recording, because my context lacked the recording's shape.
- Listed the reed calls in `scenarios_test.go`, because my context lacked which engine paths a replay drives.
