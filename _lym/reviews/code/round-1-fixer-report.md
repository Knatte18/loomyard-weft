---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, `contracts/stencils/darn/darn-fragment-bug-entry.md`:
  the opening test requirement is scoped to a fix that changes code;
  the prose-only sentence moved before the hold rule, which now opens with "Otherwise";
  the Root-Cause paragraph and template cover a prose-only fix.
  After the self-check, the "write a test" instruction is scoped to a fix that changes code too.
- F2, `contracts/recipes/darn-recipe.yaml`: the comment above `red-first` states the prose-only pass.
  After the self-check, that sentence sits before the hold rule, which opens with "Otherwise" and names the parent's record.

No test was added or changed, so there is nothing to red-check.
`lym gate test --guards` passed after each round of edits, and `lym loom lint-comments` reported nothing.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the "write a test" instruction was still unconditional: fixed as proposed.
- fix-proposal, LOW, the same unconditional instruction: merged with the finding above.
- fix-proposal, LOW, the recipe comment's hold sentence still had no prose-only exception and "that record" lost its antecedent: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
