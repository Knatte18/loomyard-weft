---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, F2 (commit `gatecli: fix F1, F2`): `cardFixerKit.earlierCommits` is now a `func() string`.
  `newCardFixer` sets it to a closure over `earlierCommitList(location)`, and `cardFixerSpec` calls it, so git is read only when a fixer spawns after a red verdict.
  The kit and `newCardFixer` doc comments say so.
  The fixer rig's kit sets `func() string { return earlierCommitsOfRig }`.
  `RedCallIsFixedAndRerun` no longer asserts the `## A guard's stale allowlist entry` heading.
  The test assertion for `earlierCommitsOfRig` is unchanged and not red-checked; F2 only removes an assertion.
- F3 (two commits, `fabricengine: fix F3`): the `beamline.go` header, `LineCommit` and `BeamLineCommits` docs and `doc.go:55` speak of a worktree pair's first-parent line, a beam pair among them.
  A second commit follows a self-check finding: "each member" is now "each member of a beam".
  The refusal text is unchanged.
- Gate repair, commit `gatecli, fabricengine: break two over-long comment lines`: the comment at `internal/fabricengine/doc.go:55` and the one at `internal/gatecli/cardfixer.go:156` reached 120 characters.
  Each is now split at a sentence boundary into lines under 120 characters.
- `go vet` and `lym gate test ./internal/gatecli ./internal/fabricengine` (tier0) passed after the repair: 0 failed.

## Self-check

- fix-code-correctness: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW: "each member" in the `BeamLineCommits` doc was beam-only wording — fixed as proposed.
- fix-consistency, LOW: `BeamCommitsPast` doc still says "the beam's first-parent line" — disputed, premise false: `BeamCommitsPast` is beam-only (`internal/fabricengine/beamline.go:99-102`, its only caller `beamcli`, as the affected-set fork confirmed).
- fix-consistency, LOW: refusal text names `lym beam create` — no change, the review directs it be left and only a beam caller reaches it.

## Disputed

- fix-consistency LOW on `BeamCommitsPast` (self-check, not a review finding). Ground: premise false. Evidence: `internal/fabricengine/beamline.go:99-102`; the function wraps `BeamLineCommits` for beam callers alone.

## Deferred

None.

## Rulings

None.
