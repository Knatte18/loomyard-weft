# Lint comments in the code-burler-fix gate call

A Code-Review fixer's own `lym gate test --gate code-burler-fix` call skipped the comment lint.
A comment-rule violation therefore surfaced only after the gate run had passed, and fixing it cost another run.
The `code-burler-fix` key in the `gate.yaml` template now lists `lints: [comments]`,
so the same call runs the tests and then lints the comment lines the branch changed.

Closes #497

## Existing hubs

A hub whose `code-burler-fix` entry holds its own `lints` list would never receive the template's new one.
A new `gate` config reinterpretation, `AddCommentsLintToBurlerFix`, therefore appends `comments` to such a list,
including an empty or null one, and keeps the other values.

- An entry with no `lints` key takes the template's list at load, so it is left unchanged.
- A list that lacks `comments` and is written through a YAML anchor or alias may be shared with another key.
  It is flagged for a manual edit with `lym config gate` and left unchanged.

## Merge danger

**Door:** one-way
**Blast radius:** gate
