## Goal

```markdown
## Seen (operator, 2026-12-05)

To pitch the closed area to people outside lym, its interface must be extremely clear:
what a lym process can do inside, a given set of folders,
and, strictly but plainly, what it can reach outside.
Today that contract is spread over the `closed-area` record's D1 to D17 and the area's ruleset file.

## Idea

One contract, printed by one verb such as `lym area show`, lists for a hub and for one session:

- **Inside:** each folder the process may read, and each it may write, per session as `area-session-folders` narrows it.
- **Outside:** each host exit by name, each socket it may connect to, and the network, which stays open.

The list is read from the ruleset the area enforces, never written by hand beside it,
and a doc page states it for a reader who has never used lym.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - no-test-for-show-link-boundary (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
