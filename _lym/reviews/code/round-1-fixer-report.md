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
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1.** `resumeParkedDriver`'s pause refusal is now a `pausedPaneError` that keeps its text and wraps the send's error.
  `start` and `resume` write it with the kind `paused`.
  The fact the review left unverified holds: `fakeDriverSender` returns any error it is given, a `*shuttleengine.PausedError` included.
  `TestResumeVerb` has a new row.
  The busy-pane start test is now the table `TestRunDriverSpawnAndWait_ARefusedResumeLineCarriesItsKindAndKeepsMarker`, with the old case and a pause row.
  The change description names the second refusal route.
- **F2.** The `DobbyRuns` table reads `PauseRefusal`, with a marked and an unmarked failed row.
- **F3.** `## Merge danger` now says `one-way` and `shed`, with one sentence naming why.
  `lym loom validate-description` passes.
- **F4.** `handedBackByPause` accepts only paused, and marked failed or blocked, stops.
  A cancelled row is added.
- **F5.** A lifted episode is dropped when the rule refuses the stop the run stands at, with a row seeding such a stored hand-back.
  The two views in `TestNextPauseEpisode_KeepsAnUnresumedHandBackAcrossANewPause` gained `PauseRefusal: true`, since an unmarked failure is no hand-back.
- **F6.** A table test covers the clears in `Goto`, `Relaunch` and `WriteFailedStop`.
- **F7.** `docs/overview.md` names the `paused` kind.
  The `start` and `resume` help texts and the `internal/loomcli` package doc name it too.

A last commit breaks a wrapped comment line on `pausedPaneError` into one sentence per line.
`lym loom lint-comments` passes.

Tests: tier 0 and tier 1 passed for `internal/loomcli`, `internal/dobbyengine`, `internal/shedengine` and `internal/battencli`.
After the package-doc commit and again after the comment commit, tier 0 passed for `internal/loomcli`.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency: LOW, the `internal/loomcli` package doc did not name `paused`: fixed.
- fix-affected-set: LOW, the same gap in the package doc: fixed (merged with the finding above).

## Disputed

None.

## Deferred

None.

## Rulings

None.
