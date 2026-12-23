## Goal

```markdown
Since pushers run on goroutines of the dobby, a takeover never ends a stalled hosted holder, and no goroutine stacks of it are kept. Before this change, a stalled pusher process was ended and its stacks kept after an hour. This run accepted the gap: the lock frees only when the dobby restarts. The work: the host keeps a per-target cancel function and a stack dump hook. When the in_process holder record names the same process, endHolder writes runtime.Stack of all goroutines to the stalled stderr file and cancels that target's context before it tries the lock again. A takeover from another process still refuses. First check that every blocking call on the pusher's path honours context cancellation.

The arbiter of run dobby-pass-wave-c21aa2-decisions left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Choice (a): accept that a stalled hosted pusher keeps its lock until the dobby restarts. The fixer adds a reason constant beside reasonHolderNotEnded in internal/runpusher/run.go saying the stalled pusher runs inside the dobby and a restart of the dobby frees the lock. noteTakeoverFailed writes that reason when endHolder declined to end an in_process holder. The change description's existing sentences on this stay. In-host recovery, choice (b), is not built in this run.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - cancelled-handover-recorded-as-refused-push (class design, severity MEDIUM, open in rounds 1)
  - release-wait-shorter-than-uncancelled-steps (class design, severity MEDIUM, open in rounds 1)
  - texts-claim-all-unbounded-lock-waits-cancel (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
