---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added the flag-only reinterpretation beam-triage-batch-cap over the hub's and each worktree's beam.yaml, but it flags only a value below the template's 240, since the proposed advice to set 240 would gain nothing at 240 and would shorten a longer value; board run_settings are not covered, since a Reinterpretation's Rewrite is handed no board and the existing per-task reinterpretations reach run_settings only through the rename step, which has nothing to rename here."
  - id: F2
    disposition: fixed-differently
    reason: "A halted run's board status reads `halted · <producer>` (runfsm.TransitionState), not `blocked · <producer>` as the finding says, so no constant set of state words was added to boardengine; boardengine gained RunStatusState and beamcli compares it with runfsm.Halted and runfsm.Paused, a paused run being stopped too."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: disputed
    ground: premise false
    rebuttal: "A run's task cannot be renamed while it runs: Store.Rename refuses every entry holding a run status with a RunLockedError, before renameSlug is reached. Only a task entry with a run status reads as a filer in flight, so a rename never releases a note that was waiting."
    evidence:
      - internal/boardengine/rename.go:65
      - internal/boardengine/rename.go:93
      - internal/beamcli/dobbytriage.go:108
  - id: F6
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- **F1.** `dobbyengine.FlagTriageBatchCap`, registered on the beam module with `RunsWithoutFile`.
  `TestLookup_BeamCarriesThePullRequestModesReinterpretationAfterThePerTaskOne` lists the new ID.
  The change description's cap bullet now names the reinterpretation.
- **F2.** A halted or paused run's notes no longer wait for the cap.
  The comment on `boardengine.RunStatus` no longer calls the state half display only.
  README, `docs/overview.md`, `role-triage.md`, `dobbyengine/doc.go`, `beamsetting.go`, `template.yaml` and the change description say so.
- **F3.** `sweepCandidates` skips a note that waits for its run; the sweep's descriptions name the skip.
- **F4.** New `boardengine.Config.HubShortname`, set by `lym board` and by retro's board opener;
  `stampFiledBy` stamps only a session whose shortname is that one.
- **F6.** The beamcli package doc names what a note carries, without a count.

### Red checks

Each test failed with the code it covers broken, and the break was then restored.

- `TestFlagTriageBatchCap`: with no lines returned, the three flagging rows got none;
  with the threshold raised, the row for 240 and above was flagged.
- `TestTriageAgent/ASweepLineTakesTheNotesTriageDidNotTakeOncePerWait`: without the skip, the sweep listed `waiting-for-run`.
- `TestHubIntakeDeps_ReadsTheBoard`: with the state ignored, the halted and paused follow-ups read in flight.
- `TestTaskCreationGuard/a_run_of_another_hub_files_a_note`: without the shortname check, `filed_by` read `some-task`.
- `TestCLI/TaskSessionFilesNotesOnly`: without `lym board` setting the shortname, the note carried no `filed_by`.

The retro board opener's setting of the shortname has no test.

### Gate

Tier 0 and tier 1 passed on the changed packages and those that run a reconcile, after the last code change.

## Self-check

- fix-code-correctness, MEDIUM, advice to set 240 on a value already at or above it: fixed with own change (flag only below 240).
- fix-code-correctness, MEDIUM, no test fails without the CLIs' shortname wiring:
  fixed as proposed for `lym board`; the retro opener stays untested, a single call with no broad test to extend cheaply.
- fix-code-consistency, MEDIUM, `run_settings` left out of the reinterpretation:
  fixed as proposed (recorded under F1, and the function's doc comment says so).
- fix-code-consistency, LOW, sweep skip lists stale: fixed as proposed.
- fix-code-consistency, LOW, `filed_by` comment in `store.go` stale: fixed as proposed.
- fix-proposal, LOW, the seeded 240 is flagged: merged with the first finding, fixed with own change.
- fix-proposal, LOW, sweep descriptions omit the run wait, uncovered notes included: merged with the sweep finding, fixed as proposed.

## Disputed

- **F5**, premise false: `Store.Rename` refuses an entry that holds a run status, so no rename happens while the filing run is in flight.

## Deferred

None.

## Rulings

None.
