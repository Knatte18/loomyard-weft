## Goal

```markdown
## Idea

A repository's PATTERN rules are written only for lym's agents, yet a committed `PATTERN.md` and `pattern/` show in the repository that it is developed with LLMs,
and agents run by colleagues on other machines follow them only by chance.
Let a repository choose between two forms, both read by lym at the anchor:

- `PATTERN.md` and `pattern/`, committed with the repository, as today.
- `PATTERN.local.md`, rendered by heddle from the hub's own entries and added to git's `info/exclude`,
  as heddle's other rendered files such as `CLAUDE.local.md` are, so it never travels with the repository.

When both are there, lym reads both.

The committed form's read at the anchor is built (f64ffd1a7):
lym reads it at the anchor, and at the worktree root when the anchor holds no `PATTERN.md`.
`internal/pattern` owns that lookup order.

## Open questions for the Discussion

- How the local form holds what `pattern/` holds today: one rendered file, or a local directory beside it.
- How heddle stores PATTERN entries with the structure webster, the plan checks, patternlint and the bouncer read: entries, ids and checks.
- The move of an existing repository's committed PATTERN entries into heddle, loomyard's own `pattern/` included, by script.
- Which form wins where both define the same entry.
- How a run adds a PATTERN entry to the local form.
  Today a Discussion declares PATTERN changes in the decision record, the implementer commits them on the task branch,
  and Code-Review checks they landed, so a rule lands, is reviewed and reverts with its code.
  A heddle write lies outside the task branch, so the local form needs a route that keeps that coupling,
  such as the run's landing writing its declared entries into heddle.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - pattern-writes-take-over-foreign-slug-entry (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
