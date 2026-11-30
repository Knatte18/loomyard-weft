---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The new realign_over_cap key holds the whole Stuck reason, not the report path alone, so a re-entry names the card count and cap too; a clear whose commit fails also puts the reason back."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The success row runs a fake seat runner instead of ending at the nil-seat-runner error, so it also pins the finding and entry conversions the finding names; plan gate rows pin SkipAheadSnapshots and the nil PlanIndex refusal."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "A missing plan directory is a finding F1, not an error (the first gate run showed it), so the error row uses an overview that cannot be read."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Round 1 fixer report

## Changes

- `3fe401703` (F1, F2, F4, F6, F7, F8, F9, F11, F13, F14):
  - F1: a realigned mark the committed record lacks is cleared and the fixer runs again.
  - F2: the over-cap Stuck reason is committed as `realign_over_cap` and returned by the first pass that reaches it.
    It replaces the report path the review proposed to store.
  - F4, F6, F7, F11, F13, F14: new rows.
    F4 and F7 differ from the proposals as the frontmatter says.
  - F8: an absent merge record or empty task base is refused, with a goto to Plan-Write as the way forward.
  - F9: `Halt` on `AheadAlignOutcome` and `RealignProposal`.
- `a9d77ddd2` (F10): the capture and defer help name Dependency-Await.
- `513fb363c` (F12): `TestRecapture` rows, including an undeclared capture step and a commit failure joined with the capture's error.
- `99000bf8b` (F3): `TestRecordAheadAlignEntries_OverRealHub`. The existing fixture could seed an approved plan.
- `33d9c2cad` (F5): `TestRecapture_OverRealHub`.
  A trivial capture command runs on a tier 1 hub, and the detached start is told a built `lym`.
- `f2a456197` (self-check): a committed realigned mark also needs its titles in the plan amendment record.
- `cb32d222e` (gate findings): the comments the gate named as wrapped now break at sentence boundaries.
  Comments only.

The tier 0 gate over `loomshed`, `shedrecipe`, `loomcli` and `internal/testkit` passed after `cb32d222e`.
The tier 0 gate over all changed packages and the tier 1 gate over `loomcli`, `driftcli`, `loomshed`, `landingshed` and `shedrecipe` passed after `f2a456197`; only comments changed since.

## Red checks

Each was run with its code broken, then restored.

- `TestDependencyAwait_Call_ReAligns`, "committed record lacks": the call was Done with no fixer run.
- `TestDependencyAwait_Call_ReAligns`, "titles no amendment holds": the same.
- `TestDependencyAwait_Call_Stucks`, "aligned tip failed once": Done instead of Stuck.
- `TestDependencyAwait_Call_Stucks`, "commit that clears it failed once": Done with the restore removed.
- `TestDependencyAwait_Call_Stucks`, "a fixer that could not run": Done instead of Stuck.
- `TestDependencyAwait_Call_Stucks`, "a refused re-capture": the resume ran no gate.
- `TestDependencyAwait_Call_RecordingErrorIsTheCallsError`: the mark stayed set.
- `TestPlanGateFindings`, informational row: the informational finding was returned.
- `TestDependencyAwaitEntry_RealignFixer`: the range started at the merged tip, and both task-base rows hit the nil seat runner.
- `TestDependencyAwaitEntry_PlanGate`, snapshot row: no `path-missing` with the exemption left on.
- `TestRunAheadAlign`, other-row, partly spent, stale report and undecodable record subtests: each failed on its own assertion.
- `TestRecapture`, the new rows: each got no reason, no error, an unjoined error or a started capture.
- `TestRecordAheadAlignEntries_OverRealHub`: the plan-ahead record was not committed, and the refusal came back as a raw envelope.
- `TestRecapture_OverRealHub`: both subtests got a refused capture.

Not red-checked: the `TestParsePlanAhead` key added to its known-keys row, and the nil-`PlanIndex`, snapshots-directory and landing-commits refusal rows.

## Self-check

- fix-consistency, LOW, "re-entry skips each marked step" docs: fixed.
- fix-consistency, LOW, over-cap Stuck lost on a crash after its clear (note outside its lens): deferred.
- fix-code-correctness, LOW, the same crash window: deferred.
- fix-code-correctness, LOW, crash inside the decision verb leaves uncommitted records: deferred.
- fix-proposal, LOW, a status commit can land the realigned mark ahead of its entries: fixed.
- fix-proposal, LOW, re-running after a crash inside the verb can record twice: deferred.
- fix-proposal, LOW, over-cap crash window: deferred.
- fix-proposal and fix-affected-set, note outside their lenses, empty range after a re-merge: deferred.
- fix-affected-set: no findings.

## Disputed

## Deferred

- **Over-cap Stuck, crash after the clear.**
  A process that dies between the clear's commit and the engine's status write loses the Stuck.
  Closing it needs the engine to acknowledge the written status to the row, which is an engine design change.
- **Crash inside the decision verb.**
  The amendment and decision records can be left appended and uncommitted, as after any interrupted `decision add`.
  This recipe has a record-row (Record-Seed), so by the verb's code a re-run refuses a dirty decision record before appending (not tested).
  Amendment titles can still be listed twice, and a re-run proposing nothing reroutes on the uncommitted amendment.
  The recovery belongs to the verb, not to this row.
- **Empty range after a re-merge (not introduced by this round, not tested).**
  A crash between `MergeParent`'s merge-record write and the merged-tip mark likely makes the next merge record a task base equal to the merged tip.
  The F8 refusal does not catch it. The fix would be in `MergeParent`.

## Rulings
