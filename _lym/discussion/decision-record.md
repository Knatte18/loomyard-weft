## Goal

```markdown
Correct what the docs say wrongly about the code.

- **Scope:** `README.md`, `docs/` without `docs/research/` and `docs/benchmarks/`, and `contracts/specs/`.
- **What to check:** only claims about code that changed since the last landed round of this job. When there is none, start from `c2fcc0054` (2026-12-25), the last sweep of the whole.
- **How:** read the code for each claim before changing the text. The code is right unless a rule in `PATTERN.md` or a spec says otherwise; then file a note with both sides and leave the text.
- Delete a text that no longer has a subject, rather than rewrite it. Add no new sections.

The change description lists each claim that was corrected. When nothing was wrong, change nothing and say so.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - overview-dobby-stale-autonomy-level-full (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
