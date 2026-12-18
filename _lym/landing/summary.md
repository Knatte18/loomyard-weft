# Lint comments in the code-burler-fix gate key's call

Closes #497

The fix row's verify step lints the change's comment lines once the Code-Review fixer hands off.
The `code-burler-fix` gate key listed no comments lint, though,
so a fixer's own `lym gate test --gate code-burler-fix` call passed while its comment lines still broke the line-break rule,
and each such finding showed only after the handoff and cost another full gate run.

- `internal/gateslot/template.yaml` now gives `code-burler-fix` `lints: [comments]`.
  The call then reports every offending comment line, with the line-break rule as its way forward, in the same run as the tests.
- A hub that tuned the key's `lints` holds its whole list, so the template value never reaches it.
  The new reinterpretation `gate-code-burler-fix-lints-comments` (`gateslot.AddCommentsLintToBurlerFix`, registered in `internal/configreg`)
  appends `comments` to a tuned `gates.code-burler-fix.lints` list that lacks it and keeps every other value.
  An entry with no `lints` key takes the template list at load and is left alone.
- The two existing gate.yaml rewrites and the new one share one encoder helper.

## Design decisions

- The comments lint runs inside the key's call rather than as a separate step the fixer must remember,
  so one call shows every failure the row's verify step would refuse.
- Only `code-burler-fix` changes.
  `darn-write` has the same gap but its writer is told to run `lym loom lint-comments` before each commit; widening it is left for a separate change.
- On a hub whose language row takes no Go gate extras, the key's call now prints the existing line saying the comments lint read no file.

## To check by hand

- After landing, hub reconcile rewrites this hub's `gates.code-burler-fix.lints` from `[tiers]` to `[tiers, comments]`; confirm it with `lym config gate`.

## Merge danger

**Door:** one-way
**Blast radius:** gate
