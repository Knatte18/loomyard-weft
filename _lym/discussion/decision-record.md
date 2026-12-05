## Goal

```markdown
## Seen (board tidy 20261205T111428Z)

`card-gate-tier0-only` (`baec05fb5`) closed issue #394, but the issue's second symptom, the cost of reading a long target list, is not addressed.

## Idea

Cut what an agent reads when a gate run names a long list of targets, such as a summary line per package instead of every target.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Build (B): one shared renderer for gate lines that join every target

Decision: Do (B) as proposed: one shared renderer in gatecli prints a target list whole up to N targets and past N a per-directory summary plus the count, used by every gate stderr line that joins every target (narrowedSteps, farmattempt, the tierSite slot label, the test-files line, the budget line, the no-targets refusal). No change to logs or run records. Leave (A), the plan card's read rule, out of this task.

Rationale: The entry's Idea names gate run output; (A) changes webster's plan card read rule, another package, and goes to a board note of its own (narrower reading at full autonomy).

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - unrelated-allowlist-commit (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
