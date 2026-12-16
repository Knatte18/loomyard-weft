---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: deleted from `triageAgentReleaseWrite` in `internal/dobbyengine/triageagent.go` the sentence that keeps a task in a project other than a done project, a beam or the bundled-fixes project a draft.
  The `feature` and operator-hold exceptions and the `depends_on` sentence stay.
  Added no level check, as the review said.
  Committed as 591de0f02.
- F1: deleted the matching bullet under `## Design decisions` in `_lym/landing/summary.md`; `lym loom validate-description` answers ok.
  That file is under `_lym`, which git does not track in this worktree, so the commit holds only the Go file.
- Left the orch's project rule in `contracts/orchrole/role-triage.md` and `contracts/stencils/autonomy/autonomy-kind-triage.md` as it stands.
- Gate: `lym gate test --guards ./internal/dobbyengine` passed in tier0, its vet, the tier0 guards and the tier1 guards; `lym loom lint-comments` answered ok.
- No test added or changed, so no red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, deferred.
  A task can be made in a project whose chain resolves to a level below the note's, with the release write open at the note's level.
  The review's `fix` says to add no level check, and its rulings drop the project exception, so the gap is accepted as ruled.
  Closing it takes a clause the review's rulings reject, which the parent would have to record.

## Disputed

None.

## Deferred

- The fix-proposal LOW above, for the reason given there.

## Rulings

None reached this round.
