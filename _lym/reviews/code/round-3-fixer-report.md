---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed statement is added with the same content, but its first sentence is split in two and the word still is dropped from the next, so each line stays under the 120-character prose limit."
---

## Changes

- F1: added a bullet to `_lym/landing/summary.md` under `## Design decisions`, after the bullet on revived strands.
  It states that a revived or launched line runs from `<anchor>/.lym/reed/launch/<guid>.sh`,
  that a tented process of the worktree may rewrite that script before the pane's shell sources it,
  and that closing the window is left to a later change.
  This carries out ruling `arbiter-r2-f23a98`.
  No code or test changed, so there is no red-check and no commit.
  `lym loom validate-description` reports ok.
- The review names as unverified whether the hub's `_tenter` policy grants sessions writes to the launch directory.
  I did not read that policy; the statement says "may", so it holds either way.

## Self-check

No fork findings: fix-code-correctness, fix-code-consistency and fix-proposal each returned none.

## Disputed

## Deferred

## Rulings
