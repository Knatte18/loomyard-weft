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
---

## Changes

- F1 (`ddd204627`): `retiredFlag` returns "<path> sets <key>: <value>, which is retired; the reconcile walk of <label> rewrites it to <replacement> and commits the file" for a renamed value in a worktree's own file.
  A new `renamedReplacement` finds the value in `renamedValues()`.
  The doc comments of `ReinterpretPullRequestModes`, `ReinterpretAutonomyFull` and `CarryAutonomyFull` say so, and the five expected rows in `reinterpret_test.go` carry the new line.
  Red-checked: with the new branch disabled, `TestReinterpretPullRequestModes` (three rows) and `TestCarryAutonomyFull` fail on the flagged lines.
- F2 (`d13e5b3a8`): `TestMoveHubDefaultsToPrime` has a `wantNoLine` field, set to `beam.pull_request` on the row where the prime sets a key still waiting for its upstream.
  Red-checked: with `Reported` always returning true, that row fails with the dropped line in the move lines.
- F4 (`b48e26c87`): `moveBeamDefaultsToPrime` passes `moveLines` only the non-refused settings while any key waits.
  Not red-checked and no test added: the review asked for none, and `hubreconcile` has no test of the notice lines at this seam.
- F3 (`d41376a57`): an empty commit carries two `Root-Cause:` trailers naming the failed load of a default-file value and the once-per-hub and once-per-machine markers that missed a worktree's own file.
- Self-check follow-up (`4f2c5a553`): stale docs of `CarryAutonomyFull` and `moveBeamDefaultsToPrime` rewritten, and three comment lines over the line limit broken.
- Gate repair (`401281fde`): the `renamedReplacement` doc comment, which the follow-up had wrapped mid-sentence, is rewritten as two sentences, one per line.

## Self-check

- fix-consistency, LOW, `CarryAutonomyFull` doc stale: fixed.
- fix-consistency, LOW, `moveBeamDefaultsToPrime` doc omits the refused lines: fixed.
- fix-consistency, LOW, F4 has no test: not made; the review asked for no test and the finding is not about a disagreement the fix introduced.
- fix-code-correctness, LOW, comment line over the limit in `beamdefaults.go`: fixed.
- fix-code-correctness, LOW, two comment lines over the limit in `reinterpret.go`: fixed.
- fix-code-correctness, LOW, F4 filter has no test: same as above, not made.
- fix-proposal, LOW, F4 can keep a refused value's line out for good while a key waits indefinitely: not changed; the review's proposal accepts it, and the walk logs the waiting keys with their way forward on every walk.
- fix-proposal, LOW, F1 line promises a rewrite for a worktree whose pair is incomplete: not changed; such a worktree is skipped by the walk before any rename, and no layer of this change reads one.
- fix-affected-set, LOW, `CarryAutonomyFull` doc stale: duplicate of the fix-consistency finding, fixed.
- fix-affected-set: F3 unchecked, being a commit message.

## Disputed

None.

## Deferred

None.

## Rulings

None.
