---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The level check is made as proposed, but after the wait is read, and a notice not batched for its level also ends the wait, so an older batched notice does not follow the newer one an hour later."
  - id: F3
    disposition: fixed-differently
    reason: "An offer naming any task no longer in draft is dropped whole and the next tick plans the rest. The proposed narrowing kept the plan read's module-label waits, which lack the just-released member, and its stored fingerprint would have kept the corrected line from ever going out."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "No key is recorded, as proposed. Logging only when the key is not in the old keys would log every tick, since the key is never stored, so the state record keeps the held key instead. A failed level or declared-wait read also leaves a held notice held."
  - id: F7
    disposition: fixed
---

## What changed

- F1 (`internal/autonomyengine/wait.go`): a held-turn notice is batched only where the autonomy-route row gives lym the item at the run's level.
- F3 (`internal/autonomyengine/release.go`): fixed differently, as above.
  The proposed change not made is narrowing `unit.Tasks` and rendering and fingerprinting from the second read.
  Evidence: `planOffers` computes `unit.Waits` while the released member is still a draft, and `offerFingerprint` does not hash `Waits`.
- F4 (`internal/dobbyengine/piecer_test.go`): new row `ADeclaredWaitLeavesTheQuietNoticeToAPiecer`.
  The table gained the `awaiting` field.
  Red check: with the `!waiting` check removed from `nudgeTakesIdle`, the row ran and failed with `piecers [] once the quiet notice's condition held in a declared wait`.
  The check was then restored and the row passed.
- F5 (`internal/autonomyengine/wait.go`): a notice past the bound ends the wait and supersedes the batched one.
- F6 (`internal/dobbyengine/runnotice.go`, `nudge.go`): the quiet notice is held back without spending its episode key.
  `nudgeTakesIdle` now also reports whether its reads succeeded, and `RunNoticeState.NudgeHeldKey` keeps the held episode.
- F7: the exception is stated in `docs/overview.md`, `internal/dobbyengine/doc.go`, `piecer.go` and `template.yaml`.
- The change description `_lym/landing/summary.md` was brought up to date and passes `lym loom validate-description`.

Commits: `0fbc213d0`, `d7f4ec414`, `d302a80e8`.
`lym gate test` passed on tier 0 and tier 1 for `internal/autonomyengine` and `internal/dobbyengine`.
No test was added for the behaviour of F1, F3, F5 or F6.

## Self-check

- fix-consistency, MEDIUM, change description contradicts F6: fixed.
- fix-consistency, LOW, change description stale after F1, F3 and F5: fixed.
- fix-consistency, LOW, `forwardPost` doc comment lacks the level condition: fixed.
- fix-consistency, LOW, `template.yaml` piecer comment lacks the exception: fixed.
- fix-code-correctness, LOW, one failed read releases a held quiet notice: fixed.
- fix-affected-set, LOW, `piecer.go` and `template.yaml` lack the exception: fixed.
- fix-affected-set, LOW, `forwardPost` doc comment lacks the level condition: fixed.
- fix-proposal, MEDIUM, a narrowed project offer omits a module-label wait: fixed differently (the offer is dropped whole).
- fix-proposal, LOW, one failed read releases a held quiet notice: fixed.

## Disputed

## Deferred

## Rulings
