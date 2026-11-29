# burler, loom: keep a review fix on the change description valid

A code review could propose a `fix` on the change description that `lym loom validate-description` refuses,
such as prose or a list on the `## Merge danger` lines, and the fixer could apply it as written.
Neither the code-review rubric nor the fix step named the format or the validator.

- `loom-rubric-code-review.md` now requires a `fix` key that edits the change description to follow the format in `loom-final-summary-spec.md`.
  It states that the `**Door:**` line holds `one-way` or `two-way` alone and the `**Blast radius:**` line one word alone.
  The bullet on a too-narrow blast radius asks for the one word that covers what the diff can break.
- `burler-step-fix.md` gains a "Change description rule" section:
  a fixer that edits `_lym/landing/summary.md` runs `lym loom validate-description` after its last edit and fixes every finding before ending its turn.
  A `fix` key proposing text the validator refuses is never applied as proposed.

Closes #300
Closes #308

## Design decisions

- A refused `fix` key does not force the finding to be fixed.
  The finding still gets its disposition in the fix step's usual order, and only a finding that is fixed is marked fixed differently, with a form the validator accepts.
- Only stencil prose changes, with no Go behavior, so no test is added: a test could only assert the static wording.

## To check by hand

- In the "Change description rule" section of `contracts/stencils/burler/burler-step-fix.md`,
  the sentences on a refused `fix` key are worded so that they do not override the disposition order stated above them.
  Check that a finding with such a key can still take any disposition that order allows.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
