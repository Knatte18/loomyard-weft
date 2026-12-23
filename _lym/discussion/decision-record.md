## Goal

```markdown
Issue #526 asks to find what holds the Bolt checkout lock for 30s. internal/lock records no holder pid or command in its lock file, so a bounded wait that runs out cannot name the holder. Record the holder (pid, command, start time) when the lock is taken, and name it in the `stayed locked` refusal of heddleengine's Renderer.read and in other bounded lock waits. The heddle run left this out because it needs a change to internal/lock, beyond the files that run touches.

The arbiter of run heddle-launch-lacks-file-entries left this work outside the run when it ruled finding F2 of round 2 at Code-Bouncer: Accept the gap: the Bolt checkout lock's holder is not named. The lock-free read and the post-wait read keep a long-held lock from failing the launch, and naming the holder needs internal/lock to record one, outside this entry's touches.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bounded-waits-without-holder (class design, severity MEDIUM, open in rounds 1)
  - cleanup-orphan-age-reset-by-lock-write (class design, severity MEDIUM, open in rounds 1)
  - holder-pid-namespace-and-reuse (class design, severity MEDIUM, open in rounds 1)
  - holder-unrecorded-on-windows-unstated (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
