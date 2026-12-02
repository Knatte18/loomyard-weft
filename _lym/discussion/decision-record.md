## Goal

```markdown
## Seen (2026-12-01)

`usage-limit-wait`'s Code-Review round 2 fixer report deferred a self-check finding (fix-proposal, MEDIUM):
once both writes of the relaunch record fail, the next successful `updateRelaunchRecord` write still drops a wait that ended in memory.

## Idea

Keep an ended wait in memory until a record write that includes it succeeds, and add a test where two writes fail and the third carries the ended wait.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - held-wait-keep-across-failed-write-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
