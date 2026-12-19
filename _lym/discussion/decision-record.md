## Goal

```markdown
## Seen

`RunPassInProcess` recovers a panic only on the pass's own goroutine, so a panic in a goroutine the pass starts, such as `stopOnCancel`'s watcher in `internal/battencli/inprocess.go`, ends the dobby and every run it drives.
A recovered panic leaves every file lock the pass held without a defer, such as the board write lock `fabricengine.Bolt.runPull` takes inside `runRule`, held by the long-lived dobby; a process exit used to free it.
The dobby gives a panicking run another pass on each probe tick, so it is retried, not halted.

## Idea

Add a deferred recover to every goroutine the batten and shed pass path starts.
After a recovered pass panic, halt that run with a mark the probe tick does not re-pass, and re-exec the dobby once no other pass is in flight, so the panicked pass's locks are freed.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - no-test-for-goroutine-panic-in-inprocess-pass (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
