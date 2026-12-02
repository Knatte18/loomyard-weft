```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads, calls or asserts it outside the changed lines, and report each member the diff leaves wrong.

**What each change affects, and whether the diff covers it**
- `gateHoldLine` was split into `gateHoldLine` and `gateHoldFacts`. Its only caller is `gateHolds`. `gatehold_test.go` asserts the notice line, and the rendered text is unchanged. Covered.
- `childRowPhase` was renamed to `RowPhase` (exported). Every call site in `timingspans.go` is updated, and no other reference remains. Covered.
- `reportcli.ComputeTiming` was extracted from the `report timing` verb. The verb calls it, with the same steps and the same failure paths, and the dobby seam in `beamcli/dobbydeps.go` is the new caller. Covered.
- `SevereDeps` gained AwaitRows, DeclaredWait, VerifyMarker, TimingMedians and RowPhase. They are wired in production in `beamcli/dobbydeps.go` and nowhere else. dobbyengine's import allowlist (`seam_enforcement_test.go`) is intact, since `runstall.go` imports only logger, pauserecord and runfsm. Covered.
- `severeRun`, `chaseStall`, `stallElapsed` and `chaseDue` changed signature or meaning. Their callers are all inside dobbyengine, and the times measured for the three existing kinds are unchanged. Covered.
- The State record gains `timing_medians`, and a run's `SevereState` gains `row`. They are written through `UpdateState`/`saveSevere`. Covered.
- The meaning of the `beam.gate_hold_factor`, `beam.gate_hold_min` and `beam.halt_chase_min` keys changed. `config.go`, `template.yaml` and `doc.go` are updated. No doc under `docs/` other than research describes these keys. Covered.
- The meaning of `[dobby chase]` lines and the gate-hold notice changed. `contracts/orchrole/role-autonomy.md`'s "## Chases" section (lines 64–78) still lists only the old kinds and says a chase comes after `beam.halt_chase_min`. The sibling task `chase-precedence-ladder` explicitly delivers this section ("contracts/orchrole/role-autonomy.md's Chases section naming each new kind with its action"), so it is not this task's member. Not a finding.
- The new readers in `battencli` use the sole parsers `verifytree.ReadMarker`, `loomshed.ReadPlanAhead` and `loomshed.ReadRaddleState`, which fits PATTERN-sole-parsers. Covered.
- PATTERN-test-stand-ins applies to the new tests. Two findings follow.
- Commit messages: none carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is required. No PATTERN changes are declared. Nothing to check.

**Findings**

1. Severity: BLOCKING. Class: design. Location: `internal/dobbyengine/runstall_test.go` (`newStallHarness`) and `internal/dobbyengine/severe_test.go:491+`.
   The new tests add hand-written stand-ins for the seams other repository modules fill in production. That breaks PATTERN-test-stand-ins: "An interface the module under test declares does not make its fake the module's own … No change adds a stand-in this rule forbids."
   - `DeclaredWait` and `VerifyMarker` are filled by battencli.
   - `TimingMedians` is filled by `reportcli.ComputeTiming` and reportengine's medians.
   - `RowPhase` is filled by `reportengine.RowPhase`. The fake maps `Darn-Write` to the phase `write`, which simulates reportengine's phase table.
   - The `severe_test.go` hunk adds one more `DeclaredWait` stand-in to an existing test.

   Evidence: diff 004 lines 42–61 and 743–753; `beamcli/dobbydeps.go` diff 002 lines 18–25. The background file `pattern/PATTERN-test-stand-ins.md` says "When it cannot, the test belongs in that module."

2. Severity: BLOCKING. Class: design. Location: `internal/battencli/dobbynotice_test.go` (`writeRecord`, `TestDeclaredWait`, `TestVerifyRunning`).
   The tests write other modules' records byte by byte instead of through those modules' own writers.
   - loomshed's plan-ahead record and raddle `state.json` are hand-written JSON. Their writers are `loomshed.UpdatePlanAhead` and `UpdateRaddleState`.
   - The raddle approval file is hand-written.
   - verifytree's marker is hand-written YAML.

   The rule says "A record of another module is written by that module's own writer … The test edits no byte of either."

   Evidence: diff 001 lines 139–148, 154, 167–176, 186–194, 215–216 and 240. The writers are in `internal/loomshed/aheadcheck.go` (`UpdatePlanAhead`) and `internal/loomshed/raddlestate.go` (`UpdateRaddleState`).

No throwaway repository was created.

Tool calls:
1. `git diff --stat` and a grep for references to the changed symbols and config keys: the context lacked the full file list and the callers outside the diff.
2. A grep of `role-autonomy.md` and the test allowlists: the context lacked the orch's chase docs and the import allowlist.
3. Read the `role-autonomy.md` Chases text and grepped the seam enforcement test and the docs: needed to judge whether that section went stale.
4. Read the allowlist in `seam_enforcement_test.go` and looked for other users of the new seams: needed to confirm dobbyengine's imports stay inside it.
5. Read the PATTERN-test-stand-ins rules from the saved output: the context held only the first 2KB of the pattern dump.
