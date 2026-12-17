## Goal

```markdown
## Seen

Intake trusts only the GitHub account of the hub's token (`internal/boardengine/intakeguard.go`):
an issue any other account wrote to waits for the operator's vetting and stays off the board.
The operator files many issues from a second account of their own, a work account and the heaviest daily user of lym,
and those issues waited as if an outsider wrote them (#481, #482, #483 on 2026-12-17).

## Idea

A hub config key lists further GitHub logins that intake trusts as the operator's own, such as `board.intake_trusted_logins`.
An issue whose author and commenters are all the token's account or a listed login is imported like the hub's own, with no vetting;
any other account still waits for the vetting.
Setting the key is the operator's step: a run session or an agent cannot add a login to it.

Operator decision (2026-12-17): issues from the operator's work account are always taken in.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - test-cost-claim-without-package-costs-counts (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
