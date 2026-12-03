## Goal

```markdown
## Seen (2026-12-03, operator)

Under `beam.autonomy: full` the orch made tasks only from `[dobby triage]` bug notes, as `role-autonomy.md` allows, and left every other note and draft task waiting.
The operator had to order each release by hand ("Fiks alt i P1"), and said full autonomy then does not work:
the orch should do what the operator would order without being told.

## Idea

Under `full`, the orch promotes and releases every note it can build on its own, not only triaged bug notes:
enhancements, research notes and draft tasks alike, as darn bundles chained by `depends_on`,
leaving only a note that waits on something outside lym, such as another machine, a credential or an operator's own trial.
It reports each release afterwards, as it does for triage.
Change `role-autonomy.md`'s Full autonomy section and the role's "making any other task stays the operator's call" to match.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - notes-filed-before-full-treated-two-ways (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
