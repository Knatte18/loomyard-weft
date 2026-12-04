```yaml
lens: code-tests
outcome: reported
```

Task: list, per critical behaviour of the diff, the test that pins it (or none), and report test-economy findings.

**Per critical behaviour: pinning test**

- Action-table verdicts at every level and the unread column: `TestDecide_ActionRows` (`internal/stopclass/stopclass_test.go`). The test pins it.
- Stamped-level alias reader (`true`, `false` and `unattended` read as `halts`, `off` and `full`): `TestReadStampedLevel`. It is also exercised through `ReadState` by the `ARecordOfAnOlderBuildCountsAsNoTriageYet` subtest in `intake_test.go`.
- No Go branch compares a level: `TestAutonomyLevels_ComparedOnlyInStopclass`, with a detector table and a scan floor.
- Overview block equals the renderer, and a changed cell fails: `TestOverviewAutonomyTable_MatchesTheRenderer`. The role file holds the table: `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`.
- Migration of `true` and `false` booleans, with a second walk changing nothing:
  - Walk: `TestEnsure_StaleWalk` covers the hub file, the worktree file, the local carry, `run_settings`, profiles and the notices. That test is the broad one.
  - Rewriters: `TestReinterpretAutonomyFull` (booleans via the `levels` rows), `TestReinterpretProfileRenamedValues`, `TestCarryAutonomyFull`, `TestRenameWorktreeValues` (boolean rows).
  - The second-walk idempotence is pinned by none.
  - The "mails the prime orch once" claim is asserted by `assertMailed` and `linesHolding`, in the same test.
  - The `RenameRunSettingsValues` boolean path is asserted only through the walk (`boardRunSettings`).
- Refusing an old value with the new name as the way forward: `TestAutonomyLevels_EveryCheckingPathTakesTheThreeLevels`.
- Circling accept (held at `full` and at an unread level, allowed at `halts` and `off`):
  - `TestCirclingVerb_Records`, `TestCirclingVerb_Refusals` and `TestCirclingVerb_AcceptsFinalizeFixReviewHalt`.
  - These cover the unread cases and the table verdict named in the message.
- Bouncer bound (`FullAutonomy` in `wiring.go`): none. This is the closure that turns an unread level into held.
- Driver `acceptHeld` (operator-step class): `TestGoDriver_HandBackClassOfAStop`, including the unread row.
- Arbiter budget accept: `TestRuleBudget`, with the table verdict text asserted.
- Level-forced settings: `TestAutonomySettingLookup`, and `TestApplyAutonomy` for loom and drift.
- Triage rules (D6 to D9), in `TestTriageStep_ListsCoveredNotesByCadenceAndLevel`:
  - Own-beam notes only, types and cadence `off`, orch down, `batch` minutes, `batch` count.
  - Due line on a probe tick, held notes, gap, cadence `off` filing, old record, unread chain, fresh-after-fetch.
  - Intake owing a line, one line per level, failed post retried.
  - The test covers all of these. It is broad.
- The post going to the dobby's own orch alone: `TestHubIntakeDeps_ReadsTheBoard` (`internal/beamcli/dobbyintake_integration_test.go`).
- Triage keys' value checks: `TestLoadConfig` rows and the triage subtest of `TestLookupTaskSettings`.
- Toggle stepping and bar words: `TestAutonomyToggle_StepsOffOnFullAndPrintsEachLevel`, plus the reedengine bar test.
- Board settings view: `TestBeamModes`.
- `ReadState` tolerating a pre-change record: the `ARecordOfAnOlderBuildCountsAsNoTriageYet` subtest.

**Findings**

1. **MEDIUM, class `design`.** `internal/loomcli/wiring.go` (`FullAutonomy` closure, about line 970). The Bouncer's fail-closed bound now asks `Decide(ActionAcceptHeld, level, read)`, and no test pins it. It guards accepting over open BLOCKING findings when the level does not read, which is run-state corruption. The closure is wiring and sits behind the `FullAutonomy` seam; I found no test in the diff that reaches it with an unread level. `TestCirclingVerb_Refusals` covers the circling verb, not the Bouncer.
   - Evidence: `internal/loomcli/wiring.go` hunk at diff `029-internal-loomcli-part2.diff` lines 35–43.
   - Fix: add an unread-level row to an existing wiring or Bouncer test rather than a new test. I could not verify which test drives `FullAutonomy`.

2. **LOW, class `consistency`.** `internal/arbiterstop/budget_test.go`. `wantClosedText` is asserted only on the two `none` rows, so the `held` and `none` message format is pinned just there. It is a small assertion on existing rows, not redundant. It is no finding.

3. **LOW, class `design`.** Test economy: `internal/stopclass/levelscan_enforcement_test.go`. The 14-row `Detector` table tests the scanner's own helpers. It is test-of-test code. The PATTERN entry is marked `(test)` and the scan itself runs over the real tree, so the table is arguably the guard's own proof. Keep it; raised only to record the judgement.

No narrow-test duplicates found. The new triage subtests are subtests of one broad test, and `TestLookupTriage` covers only the struct fill and the JSON number.

**Tool calls**: none made. My context already held every diff I needed.
