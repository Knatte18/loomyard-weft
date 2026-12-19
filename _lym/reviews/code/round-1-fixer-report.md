---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed line, that staleHub is the package's one hub template, still depends on what else the package registers, so a second registration would falsify it as the finding describes. The line now states only that the template is built once however many tests copy it."
  - id: F2
    disposition: fixed
---

## What changed

- F1: `internal/hubreconcile/ensure_integration_test.go`, the `staleHub` doc comment (fixed differently).
  Committed as `64f957b58`.
- F2: `_lym/landing/summary.md`, first bullet under `## Design decisions`.
  It now counts the copy's process and the setup that subtests repeat, and states that the walk inside `arrangeUnpushedHubWide` was not measured.
  `lym loom validate-description` passes.

No test was added and no assertion changed, so nothing was red-checked.

The gate was `lym gate test --host local --guards ./internal/hubreconcile`, with no failures.
It ran on this machine because the farm refuses this hub's `lym` build.
The package's own tests tagged for tier1 were not run; the only code change is a comment.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, "also" in the F2 bullet has no antecedent: fixed. Merged with the first fix-proposal finding.
- fix-proposal, MEDIUM, "also" in the F2 bullet has no antecedent: fixed.
- fix-proposal, MEDIUM, the reason for not folding separate tests was removed: fixed.
- fix-proposal, LOW, the conclusion did not follow and "takes the second template build" read as adding it: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
