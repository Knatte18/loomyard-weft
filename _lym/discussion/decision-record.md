## Goal

```markdown
## Seen

tenter's lym-agent policy grants a tented session connect on every hub's creel socket, by design (ten:orch, 2026-12-11).
tenter therefore cannot stop a tented session from posting to creel under another strand's name; only creel's daemon can.

## Idea

The daemon checks each post's claimed sender against the peer it reads (SO_PEERCRED, pidfd, the strand identity record), and refuses a mismatch.
A test posts from a tented session under another strand's name and expects the refusal.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - stripped-entry-placement-check-skipped-when-untented (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
