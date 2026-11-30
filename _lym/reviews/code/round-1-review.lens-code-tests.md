```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, the test that would fail if it broke, and the gaps.

**Behaviour → pinning test**
- `Fabric.LandingCommitsBetween` (keying by trailer, newest first, unknown `to` ref) → `TestLandingCommitsBetween_KeysTheRangesLandingsByRun`. An unresolvable `from` ref has no row.
- `loomcli` `LandingCommits` seam (narrows the map to the told slugs) → none.
- `recordAheadAlignEntries`, which is the real `RecordRealign`: the commit pathspec carries `plan-ahead.json`, the JSON refusal is decoded, the call runs with an empty strand → none. Only fakes stand in for it.
- `decisionVerb` admitting the `ahead-align` label in process and refusing it from the flags → `TestDecisionVerb_AheadAlignLabel`, both subtests.
- `CheckMainCapture` at a running Dependency-Await, at its capture halt and at another halt → `TestCheckMainCapture`, the new rows.
- `deferAdmitted` at a Dependency-Await capture halt and refused at another halt → `TestDefer`, the new rows, and `TestRecapture`'s `Defer` check.
- The `startMainCapture` split → existing Drift-Baseline tests (the baseline test files are unchanged) and `TestRecapture`.
- `Recapture`:
  - The skips for drift off, no scope, scope off, deferred scope and a passed capture on the tip, the wait on a held lock, a child that passes, a child that fails, a child that leaves no record, an in-process run after a breakaway refusal, a HEAD off the tip, and a config that fails to load → `TestRecapture` rows.
  - A failed in-process capture (`ran` with a failed record), a passed record whose head is not the tip, a `cfg.Step` error, a `RunCapture` error, and the commit failure joined with the error → none.
- `ParseRealignReport` → `TestParseRealignReport`. An empty document has no row.
- `CheckRealignReport` → `TestCheckRealignReport`.
- `AheadAlignTable` → `TestAheadAlignTable`.
- `RunAheadAlign`:
  - A pass after a re-prompt with the attempt record removed, turns running out, a fresh session over spent turns, a session that did not start, and the findings file written → `TestRunAheadAlign`.
  - A resume over partly spent turns (`Spent` 1 gives `turnsLeft` 2), archiving a stale report, an attempt record that does not decode → none.
  - Keeping the attempts apart from Parent-Align's → none.
- The ahead-align seat in the shuttle parity table → the existing parity tests that range over `seatTables` (`producers_test.go:732`, `seats_test.go:197`).
- The `realign_cap` default of 8 and the refusal of 0 → `TestLoadTapestryConfig` rows.
- The recipe row's `realign_cap_setting` → `TestTapestryBlocks`.
- `shedrecipe` `realignCap` (the value, no setting named, 0, not a number) → `TestDependencyAwaitEntry_RealignCap`. A malformed reference → `TestDependencyAwaitEntry/MalformedCapSetting`. The float64 and int64 branches have no row.
- `renderLandingCommits` → `TestRenderLandingCommits`.
- `fillRealignSeams` → none. This covers:
  - the `Realign` closure: the `from` tip from `TaskBase` with `MergedTip` as fallback, the finding and entry conversions, the `SnapshotsDir` and `LandingCommits` refusals;
  - the `PlanGate` closure: `SkipAheadSnapshots` set, the `PlanIndex`, `AnchorPath` and `WorktreeRoot` refusals;
  - the `Recapture` closure, which passes `row.Name`.
- `PlanGateFindings`, a plan that does not parse → `TestPlanGateFindings`. Informational findings left out, F-numbering over several findings, the card carried, and a `PathError` returned → none.
- `DependencyAwait.Call`:
  - A settled record plus an amendment record rerouting → `ReAligns/"a re-entry over the settled record with the amendment present routes again"`.
  - A settled record with no amendment clearing the mark → `IsDoneAtOnce`.
  - The clean route: merge, recapture, align tip, merged, settled, clear → `ReAligns/"a clean gate…"`.
  - Entries under the cap (at the cap: 2 cards, cap 2), recorded with the mark in their commit, the `Cards:` sentence, a reroute keeping `ahead_of` → `ReAligns/"entries under the cap…"`.
  - A re-entry over a realigned record skips the fixer → `ReAligns/"a re-entry after the entries were recorded…"`.
  - A merged record runs the gate and the route alone → `ReAligns/"a resume over a merged record…"`.
  - Over the cap, then a resume after a hand-recorded entry → `Stucks/"the re-align cap"`.
  - Gate findings with no amendment → the `Stucks` row.
  - A refused re-capture → the `Stucks` row.
  - A fixer failure → the `Stucks` row.
  - A recording refusal with the mark put back → the `Stucks` row.
  - The merge's three refusals at both rows → the `Stucks` rows.
  - An error from `RecordRealign` (not a refusal), with the mark put back and the error returned → none.
- `realignCardCount` → `TestRealignCardCount`.
- Acceptance criteria:
  - A re-capture over a real hub, through the detached child and in process, with the local parent behind origin, and Drift-Await then finding the head equal to HEAD → none (the summary's "To check" admits it).
  - The resume after `lym drift capture` or `lym drift defer` at the halt going on to step 5 → none at the row's level.

**Findings**

1. MEDIUM, design, `internal/loomcli/aheadwiring.go:67-96` (`recordAheadAlignEntries`)
   - Summary: the real recording has no test.
   - Nothing pins that its commit carries `loomengine.PlanAheadRecordRel()` beside the entries, which D5 step 6 requires: the realigned mark in the same commit as the entries.
   - Nothing pins that a refusal envelope is decoded into the text the row's Stuck quotes, or that an empty strand passes `decisionCallerRefusal`.
   - Evidence: `internal/loomshed/dependencyawait_test.go:115-127`. The `RecordRealign` fake commits the mark itself, so `TestDependencyAwait_Call_ReAligns` checks the fake's contract, not the wiring. A grep of `internal/loomcli` tests finds no caller of `recordAheadAlignEntries`.

2. MEDIUM, design, `internal/shedrecipe/entries_dependencyawait.go:91-154` (`fillRealignSeams`)
   - Summary: no test reaches the after-plan seams the entry wires.
   - Untested: the D7 `from` tip, the merge record's `TaskBase` with `MergedTip` as fallback; the request-to-fixer finding conversion and the report-to-proposal entry conversion; `SkipAheadSnapshots = true` on the plan gate; the refusals for `SnapshotsDir`, `LandingCommits` and `PlanIndex`.
   - Evidence: `entries_dependencyawait_test.go` tests only `realignCap`, `renderLandingCommits` and the before-plan merge record. A grep of the `shedrecipe` tests for `Realign(`, `PlanGate(` and `fillRealignSeams` finds nothing.

3. MEDIUM, design, `internal/landingshed/aheadalign.go:263` (`RunAheadAlign`, attempts keyed on `in.Row`)
   - Summary: the criterion "It keeps its fixer attempts apart from Parent-Align's" has no reaching row.
   - No test seeds a Parent-Align attempt record and checks that the ahead-align run neither reads it nor spends it.
   - Evidence: `aheadalign_test.go:253` and `:321` use only `f.in.Row`, which is Dependency-Await. The criterion is under D5 in the decision record's `## Acceptance criteria`.

4. MEDIUM, design, `internal/driftengine/recapture.go` and `internal/loomcli/darnwiring.go` `pairMergeBase` over a real hub
   - Summary: the criterion that the re-capture passes through the detached child as well as in process, with the local parent behind origin, and that Drift-Await then finds the capture's head equal to HEAD, has no test.
   - `TestRecapture` drives fake seams with HEAD equal to the branch point by construction.
   - Evidence: `recapture_test.go:457-475`, where `newRecaptureFixture` sets `head` and `branchPoint` to the tip. The summary's "To check" section names the gap.

5. MEDIUM, design, `internal/loomshed/gates.go:321-345` (`PlanGateFindings`)
   - Summary: only the unparsed-plan branch is tested.
   - Untested: informational findings left out, a finding's card carried, F-numbering over several findings, and the `fs.PathError` return.
   - Leaving out informational findings decides between a Done and a Stuck at step 8.
   - Evidence: `dependencyawait_test.go:575-593`, the only row.

6. LOW, design, `internal/landingshed/aheadalign.go:302` and `:343-352` (`archiveStaleRealignReport`), plus the partial-resume turn arithmetic at `:306-313`
   - Summary: nothing tests that a report a stale session left is moved aside and never passes the new session's first check.
   - Nothing tests a call over a partly spent record (`Spent` 1) giving gate `Attempts` of 2 and stopping at the cap.
   - Nothing tests that a record which does not decode returns a `Failure`.
   - Evidence: `TestRunAheadAlign` at `aheadalign_test.go:677-757` has the four subtests above.

7. LOW, design, `internal/driftengine/recapture.go:270-292`
   - Summary: these `Recapture` paths have no row:
     - a failed in-process capture (`ran` with `CaptureFailed`);
     - a passed record whose `Head` is not the tip;
     - a `cfg.Step(stepCapture)` refusal;
     - a `RunCapture` error;
     - a failed commit of the drift directory joined with the error.
   - Evidence: the `TestRecapture` table at `recapture_test.go:321-412`.

8. LOW, design, `internal/loomshed/dependencyawait.go` `recordEntries`, its error branch at lines 291-296 of diff piece 012
   - Summary: a `RecordRealign` that returns an error rather than a refusal has no row. Nothing checks that the mark is put back and the error wrapped.
   - Evidence: the fake at `dependencyawait_test.go:115-127` returns only a refusal or success.

9. LOW, design, `internal/loomshed/dependencyawait.go` `realign` on a resume after the capture halt
   - Summary: the criterion that the `lym loom resume` after `lym drift capture` or `lym drift defer` at the halt goes on to step 5 has no row-level test.
   - The "a refused re-capture" row stops at the Stuck and never resumes with `Recapture` answering empty.
   - Evidence: `dependencyawait_test.go:466-476`.

Tool calls:
1. Grep of the test files for `recordAheadAlignEntries`, `fillRealignSeams` and the seam calls, `SeverityInformational`, the ahead-align parity and stencil tests, and the attempt paths: the manifest held no test-file contents for these.
2. Grep of `aheadawait_integration_test.go`'s test functions, the diff stat of it and of `shuttleparity`, and the parity test's loop over `seatTables`: needed to tell whether an existing tier-1 test or the parity test reaches the new wiring.
