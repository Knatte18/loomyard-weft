# Keep a code-review fix on the change description valid

A code-review finding could propose a fix to the change description that its validator refuses,
such as prose on the `**Door:**` line or a list of packages on the `**Blast radius:**` line,
and the fixer applied it as written.
Neither the review rubric nor the fix instructions named the description's format or its validator.

## Changes

- `contracts/stencils/loom/loom-rubric-code-review.md`: the change-description bullet now requires a `fix` key that edits the description to follow the final-summary spec, which `lym loom validate-description` checks.
  It states that `**Door:**` holds `one-way` or `two-way` alone and `**Blast radius:**` one word alone.
  The merge-danger bullet's blast-radius finding now proposes the one word that covers what the diff can break.
- `contracts/stencils/burler/burler-step-fix.md`: a new change-description rule has a fixer that edits `_lym/landing/summary.md` run `lym loom validate-description` after its last edit and fix every finding before ending its turn.
  A `fix` key that proposes refused text is fixed differently, in a form the validator accepts.

## Design decisions

- The fixer's rule lives in the shared fix step rather than in one recipe's row instructions, so every recipe's code-review fixer gets it.
  The rule applies only when the fixer edits the description, so plan and discussion fixers are unaffected.
- No test is added.
  The change is stencil prose only, and a test asserting a stencil's static prose is no test of behavior.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
