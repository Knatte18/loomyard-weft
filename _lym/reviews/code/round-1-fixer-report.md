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
---

## Changes

- F1: `RenameScribeSkills` in `internal/languageconfig/reinterpret.go` writes an emptied list in flow style and moves the key's line comment onto it.
  `skillsNode` returns the key node beside the list node.
  Commit `cdbdb631b`, with F5.
- F2: `contracts/stencils/loom/loom-fragment-test-economy.md` now says only a critical break is a costly mistake. Commit `66ac17671`.
- F3: `contracts/stencils/loom/loom-rubric-code-review.md` names the code skill of the diff's language. Commit `893514b4c`.
- F4: the change description warns every hub that sets its own skill list for a role that writes, plans or reviews tests.
  `lym loom validate-description` passes.
- F5: the drop notice says scribe is retiring its build skills. Commit `cdbdb631b`.

No test was added or changed, so no red check applies.
F1 was checked with a temporary test in `internal/languageconfig`, removed before the commit:
a commented block list, a list with head, item and foot comments, and a flow list each gave `skills: []` with the comment on its line.
`lym gate test --guards ./internal/languageconfig ./internal/hubreconcile` passed on all the fixes together, before they were committed one group at a time.
`TestEnsure_StaleWalk` is skipped in tier0 and passed in a tier1 run of its own.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
