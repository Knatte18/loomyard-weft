## Goal

```markdown
## Seen

On 2026-12-11 at 08:20 the loomyard hub's status bar read `sync: 1401m`, though Bolt was one commit ahead of origin
and origin's `main` held board commits from 08:13.
The hub's push ledger held a `board` entry with `first_owed` 2026-12-10T13:33:20+01:00,
and `clear.json` held 2026-12-10T08:59:25+01:00, which is the 1401 minutes the field showed.
One long-lived `lym loom pusher --board --round-window` process held the board push;
every other board pusher logged that it exits and leaves the push to the pusher holding the lock.

The board's pushes succeed, but its ledger entry never clears.
While runs are going, Bolt gains a commit every few seconds, so the board is owed again at once,
and the hub never reaches a moment with no owed target that `clear.json` records.

## Idea

The sync field measures how long the oldest owed work has waited,
so a push that carries a target's commits resets that target's `first_owed` to the first commit it did not carry, or clears it.
`clear.json` then never holds the field at a time all later pushes moved past.
Check first whether the round-window pusher settles its entry after a push that succeeded while new commits came in.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dobby-owed-since-ignores-older-landings (class consistency, severity MEDIUM, open in rounds 1)
  - merge-danger-call-understates-retired-clear-record (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
