## Goal

```markdown
## Seen

A tented session writes the records store's git far beyond its own-branch commits (scope call on tent-records-git-via-broker, 2026-12-15):
Bolt board commits from about 45 callers outside `fabricengine` (boardengine, loomcli, driftengine, configcli, hubevents, batten, beam, tender, weaver, webster and more),
and every verb that fetches or pulls the records store (`Bolt.Pull`, `PullThenCommitWritten`, `PullWeft`, boltreplay and realign) writes refs and objects.

## Idea

Extend the broker's records request with Bolt board commits of paths and Bolt and records pulls, with host-side rules,
a `fabricengine` seam that takes the broker route inside a tent, and host-side locking that cannot deadlock with the board and records write locks the tented verb holds.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bolt-push-retry-replay-realign-in-process (class scope, severity MEDIUM, open in rounds 1)
  - hub-pull-board-side-reads-as-up-to-date (class design, severity MEDIUM, open in rounds 1)
  - records-pull-refusals-and-undo-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
