---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "One alarm per divergence as proposed, with two changes: a rescue deferred by an unreachable origin or a held teardown lock alarms no one, as PATTERN-pair-remote gives such an owed push no notice, and the recorded key is reset once the check finds no divergence, since a gone branch or an ended run gives the same key every time."
  - id: F9
    disposition: fixed-differently
    reason: "The rows are in TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush, not seams_test.go: the seams_test fixture is a bare gitdir file, and the refusal read needs real branches."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The diverged branches' way forward replaces the entry's in the pusher's check alone. The other checks pause the run, and their resume needs every stop of the entry settled, so they keep the entry's way forward."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

## What changed

- **F1:** a stopped entry with a diverged, rewound, rewritten or gone branch of its own now rescues both sides. Docs, PATTERN-pair-remote and the change description say so.
- **F2:** `PushRescue` takes the slug and holds its teardown lock shared.
- **F3:** PATTERN-owner-machine says what the pusher's check and the other checks do. The bullet's first line, which said a push needs an active entry, was corrected too.
- **F4:** a landed push and a kept level entry clear `Entry.Rescues`.
- **F5:** new `shedrun.RescueNoticeFile` and the `rescueFailureNoticed` seam; new `fabricengine.ErrRescueDeferred`. `shedrun` was read and does own such paths.
- **F9, F10, F11:** new rows and tests. `rescueRunTips` takes a clock, so the F10 test gets distinct branch names without waiting.
- **F12:** a failed ledger write is reported as `record the rescue branches`.
- **F13:** `fabriclayout.Rescue.Ref` holds the namespaced ref when it differs from the branch name, and the alarm names it. No test covers the namespaced case.
- **F14:** as in the frontmatter.
- **F15:** the pause is read again after a passing guard, once the earlier check stop is cleared.
- **F16:** doc line corrected.

Red checks, each with the covered code broken:

- `TestPrePushCheckGuard`: rescuing the code side alone, dropping the alarm dedup, using the entry's way forward and dropping the deferred exception each failed it.
- `TestRescueRunTips_KeepsOneRescueBranchUntilTheTipIsRewritten`: ignoring the recorded name failed it (`opened = true, true, true`).
- `TestExemptPusherFromPauseGate`: exempting the board failed it.
- `TestPathConstructors/RescueNoticeFile`: another file name failed it.
- `TestRun`: removing the second pause read failed the hold rows.
- `TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush`: inverting the beam condition failed the rescued-class rows and the beam row.

The last gate run, tier1 over the touched packages and `internal/testkit`, passed.

## Self-check

- fix-code-correctness, MEDIUM, a transient rescue failure alarms and uses up the key: fixed differently (`ErrRescueDeferred`).
- fix-code-correctness, LOW, the alarm key is never reset: fixed.
- fix-proposal, LOW, "once per divergence" not held for a gone or ended divergence: fixed, same as the line above.
- fix-consistency, LOW, docs describe one pause read: fixed.
- fix-consistency, LOW, the second pause read left an old check stop standing: fixed.
- fix-consistency, LOW, docs still say only the refused tips are rescued: fixed.
- fix-affected-set, LOW, the same stale docs: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
