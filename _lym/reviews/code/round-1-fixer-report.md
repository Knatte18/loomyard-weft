---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Both findings share `internal/gatecli/targetpath.go`, so they landed in one commit, `fefc08547`.

- F1: `withRerootedTargets` now prints through the new `rerootedLine` in `internal/gatecli/targetpath.go`.
  It names only the targets whose read form differs from the typed form, so a target that exists in the run dir is no longer listed as naming nothing.
  The in-place `run.invocations[i].targets = targets` assignment is unchanged.
- F2: `markedScope` in `internal/gatecli/only.go` keeps the typed list, and when the reread differs it prints the same line through `rerootedLine`, with the label "the marked scope" and the guard module dir.
  `narrowedLine` still reads the reread forms.

No test was added or changed, so no red-check applies.
The existing reroot assertion (one target, all changed) is unaffected.
`lym gate test --guards ./internal/gatecli` passed (tier0, tier0 vet, tier0 guard, tier1 guard).
`lym loom lint-comments` reported no finding.

## Self-check

Three forks ran; each returned a report and none found anything.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
