---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The review's wording puts the clause 'so a session reads ...' inside the comma list of filled placeholders, so the items after it read as objects of 'reads'. The list names the hub directory and its [read] grant, and what a session reads through it is a sentence of its own after the list."
  - id: F2
    disposition: fixed
---

## Changes

- F1, `docs/overview.md`: the paragraph on the shipped agent policy names the hub directory, granted `[read]` alone, among the filled placeholders,
  and states that a session reads the prime's and every other worktree's files through that grant.
  Commits `21abea35d` and `22e9ca8a8`.
- F2, `internal/tenting/tenting_test.go`: `boltWith` builds a hub directory with the Bolt checkout in it and returns both,
  and the `"hub"` stand-in is that directory.
  Commit `a4ec4a1b1`.
  Red-check: with `forAgent` filling `hub_dir` from `boltDir` in place of its parent,
  `TestForAgent/SetsTheHubThatHoldsTheBolt` ran and failed on the `hub_dir` value.
  The fill is restored, and `git diff` showed the test file alone.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (the F1 clause inside the placeholder list): fixed as proposed, in `22e9ca8a8`.
- fix-proposal, LOW (the same clause, merged with the finding above): fixed as proposed, in `22e9ca8a8`.

## Disputed

## Deferred

## Rulings
