---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Fixed as proposed, with three changes: the held entry is keyed on slug and halt key, since two runs can share a halt key; a retry of an escalation reads the round again and drops a halt that is no longer held; tendercli.HoldRun answers nil once its entry is written, so a retry never re-holds a resumed run. The ownership refusal could not be told apart, so tenderengine.ErrRunOwnedElsewhere was added."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "release reports nothing and records no per-edge reason. It adds an edge only to a slug that, on its fresh reading, runs or stands released, or is a member of the unit. The proposed dropped-set filter removes the edge to a task that was dropped because it had started."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The read error is returned as proposed. The doc comment promises no later read, since only a further notice of the halt causes one; role-autonomy.md now tells the orch to hold a run lym did not hold."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "The settle branch is removed and a held run's question is asked as any question is. It keeps its row's instruction, not the information frame, which would tell the orch to leave a real question unanswered."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

## Changes

- F1, F11, F15, F16: `autonomyengine/held.go`, `module.go`, `relay.go`, `mailbox.go`, `doc.go`, `beamcli/dobbyautonomy.go`, `tenderengine/pause.go`, `tendercli/deps.go`.
- F2, F3, F4, F9, F10: `autonomyengine/release.go` and `release_test.go`. For F9 the unverified fact holds: `validateWrite` refuses a dangling `depends_on`.
- F5: `dobbyengine` (`swept_at`, `Started`), `role-triage.md`, `docs/overview.md`.
- F6: `board-policy.md`, `docs/overview.md`, `README.md`. The rendered `.claude/skills/board-policy/SKILL.md` is not edited by hand.
- F8: `_lym/landing/summary.md`, whose text also follows F1, F2, F3, F5 and F15; `lym loom validate-description` passes.
- F12, F13, F14, F17: the stencils, the glossary and `stencils.go`.

The verify gate then failed `TestGofmt_ModuleFilesAreFormatted` on `release.go`, `dobbyautonomy.go` and `triage.go`.
`lym loom fmt` reformatted the three files, committed on their own with no change in behaviour.
After that, a tier 0 run over `internal/testkit`, `autonomyengine`, `beamcli` and `dobbyengine` passed.
The tier 0 and 1 run over the changed packages passed before the reformat.

Red checks, each test run and failed with the code broken, then restored:

- `TestModule_HoldsARoundTheTableHoldsAtFull`: without the retry step it failed on the retried hold; without the round reading in the `settle: operator` branch it failed on the note naming F1.
- `TestModule_ReleasesTheDraftTasksAtFull`: without project member edges `member` stayed draft; without the draft re-check `raced` lost its run status; without the dropped-edge filter `after` waited on `dangling`; building `depends_on` from nothing lost `follower`'s `typed` edge.
- `TestTriageAgent/ASweepLine…`: with a swept note never retaken, no second agent started.

Not red-checked: the `follower` edge to the started `raced` against the replaced dropped-set filter, and the ownership-refusal step of the hold test.
`tendercli.HoldRun`'s nil answer after a written entry has no test.

One residual: a `settle: operator` hold that never wrote its entry is retried without a way to tell that the halt still stands.

## Self-check

- fix-code-correctness, MEDIUM, malformed escalation record never held: fixed-differently (doc comment and the orch's hold rule).
- fix-code-correctness, LOW, retry re-holds a resumed run: fixed.
- fix-code-correctness, LOW, no test for the lost edge: fixed.
- fix-consistency, MEDIUM, motif forbidden by `role-triage.md`: fixed.
- fix-consistency, MEDIUM, orch not told to hold after a failed hold: fixed.
- fix-consistency, LOW, triage agent not told of outside waits: fixed.
- fix-proposal, MEDIUM, dropped filter loses an edge to a started task: fixed.
- fix-proposal, MEDIUM, retry puts back a lifted pause: fixed.
- fix-proposal, LOW, corrupt record never held: fixed-differently (as the first line).
- fix-affected-set, MEDIUM, motif prohibition: fixed (duplicate).
- fix-affected-set, MEDIUM, orch hold rule: fixed (duplicate).
- fix-affected-set, LOW, glossary task entry: fixed.
- fix-affected-set, LOW, `TriageState.Held` comment: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
