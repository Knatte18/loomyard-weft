## Goal

```markdown
`pattern-shorten` (`e779db993`) left each mismatch where it was not plain which side is right. The list stands in that commit's message, under "It is not plain which side is right in these" and in the paragraph on two other texts after it.

## The change

1. For each, read the code, its history and the rule's reason, and decide the right side.
   - The code has a deliberate reason: the text follows it, stating the exception with its bound.
   - The code breaks the rule by accident: fix it here when small, else file a note of type `bug`.
   - Never widen a rule or an allowlist only to make a mismatch go away.
2. `pattern/PATTERN-daemon-wakeups.md` now states exceptions to the backoff rule that the old text gave only as intervals in a list. Decide for each whether it is an exception, from the code.
3. `pattern/PATTERN-peer-join.md`, on linking through a relay and over SSH: compare with the version before `e779db993` and with the code, and restore any rule on who a machine admits that was lost. This matters most, since it guards who may join.
4. Keep every file within the size cap.

The change description gives each mismatch, the side chosen and why.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - peer-join-stale-status-dials-ssh-peers (class consistency, severity MEDIUM, open in rounds 1)
  - peer-join-wsl-listen-address-missing (class consistency, severity MEDIUM, open in rounds 1)
  - reed-display-only-option-list-claimed-complete (class consistency, severity MEDIUM, open in rounds 1)
  - wakeups-fixed-interval-list-incomplete (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
