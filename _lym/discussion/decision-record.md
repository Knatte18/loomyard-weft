## Goal

```markdown
## Seen

On 2026-11-29 one `lym loom decision add` of a single entry took 43 to 44 s from the orch on Neve, at load 16 to 25 on 12 cores;
a second one hung past a minute and the operator stopped it.
A code read (no timings) found that the verb itself never pushes or fetches, but it waits with no time limit on two file locks:

- `board.lock`, in `copyRecordToBoard` through `StoreDecisionRecord` (`internal/boardengine/decision.go`, `board.go`).
  Other verbs hold `board.lock` across a wait on the Bolt push lock and then a fetch:
  `PullThenCommitWritten` and `Bolt.Pull` through `pullFirst` (`internal/fabricengine/bolt.go`),
  called from `SetStatusPushed`, the dobby's `pullBolt`, hubreconcile, ownerset and batten catchup.
  The background pusher holds the push lock for its whole push, retries included, so with many runs these waits queue up.
- The weft write lock, in the record commit (`commitweftpaths.go`), which `lockWeftForReplay` holds across the push-lock wait in the same way (`pull.go`).

Smaller costs: `checkDarnRecord` runs one `git show` per past version of the record, and `notifyLiveRuns` backs off from 1 s when the creel daemon must start.

## Idea (operator, 2026-11-29)

Pushing is asynchronous and batched in the background, so no verb waits on a push, directly or through a lock held by a pusher or puller.

- Never hold `board.lock` or the weft write lock across a push-lock wait or a fetch:
  fetch without the write lock, then take it only for the local replay and commit.
- `decision add` returns once the record is committed locally and the live agents are told, in about a second.
- Measure each step of the verb under load before and after.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - lock-order-flip-deadlock-with-base-binaries (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
