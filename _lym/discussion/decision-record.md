## Goal

```markdown
## Seen (gate-target-list-read-cost, 2026-12-05)

After the arbiter settled Code-Review round 1, Finalize blocked: `internal/gatecli/doc.go` held one uncommitted line on top of the fixer's commit `27dd384e8`.
The tackler handed it back, since its role runs no git command that changes anything; the orch may not edit or commit in a task pair either.
The only route left was asking the shed driver to commit it.

## Idea

The row that made the edit commits it before it ends, enforced by its gate, or Finalize commits a leftover edit of the run's own agents as a fix commit and names it in the change description, instead of blocking.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - describe-clean-gate-findings-say-commit (class design, severity MEDIUM, open in rounds 1)
  - describe-undoes-leftover-edit-instead-of-committing (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
