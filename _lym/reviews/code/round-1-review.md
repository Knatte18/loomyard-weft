---
verdict: APPROVED
---

The review range `85bfd4c7d176ee33a69b60056c54f17cea7a06ed..HEAD` holds no commits: HEAD is `85bfd4c7d`.
The parent's added entry, `No bug fixed: the parent lock grants in queue order`, says the run lands no code and that its change description is a stop report naming the evidence.
The empty range and `_lym/landing/summary.md` do what that entry asks.
No lens fork raised a finding.

## Focus entries, each driven

- **Range against the answer key:** the range carries no code, as the added entry asks.
- **Evidence against the archived logs:** checked against `_bolt/.lym/log-archive/{farm-compiler-crash-as-failure,farm-skip-selftest-fallback}`.
  Trace `ed27373fff11bbf0` is `farm-compiler-crash-as-failure` and trace `b0b2336817053abc` is `farm-skip-selftest-fallback`.
  Each timestamp, quoted line, holder and duration in the summary matches a logged line:
  waiting at 13:35:07.080 and 13:40:53.746, both with holder `intake-real-issue-filter`;
  `holder=""` at 13:40:56.430;
  `granted=true waited=5m49s` at 13:40:56.433;
  and the second grant at 13:47:37.680, logged with `waited=6m44s` behind `farm-compiler-crash-as-failure`.
  Trace `ed27373fff11bbf0` logs a single `waiting for the parent lock` line and no `changed holder` line before its grant.
  `parentGuard.ensure` logs `waiting` once, at the start of a wait, and `changed holder` on each later change, so the wait ran unbroken from 13:35:07.
  13:35:07 to 13:40:56 is the 5m49s logged.
- **The test the summary cites:** `TestTryAcquire_GrantsWaitersInTicketOrderSkippingDeadOnes` (`internal/parentlock/store_test.go:98`) queues three waiters behind a holder.
  After the holder releases, it asserts that `last` is refused on the free record (line 120) and that `first` is granted (line 123).
  This matches the summary's description.
- **Grant order in the code:** `tryAcquire` grants a free record only to the first live ticket of an uncovered run.
  `liveTickets` sorts by `Front`, then by `QueuedAt`.
  `keepTicket` returns early when the ticket file exists, so a waiter keeps its first `QueuedAt` across `Acquire`'s polls.
  An attempt that finds the lock free but not its turn carries the zero record, which `lockWaitKind` reads as a `lock_queue` stretch.
  That is what `holder=""` means in the log.
- **Rubric checks on the summary:** it names no tooling.
  `lym loom validate-description` passes.
  `two-way` / `none` fit an empty diff: nothing changes, so a revert has nothing to undo and nothing can break.

## Rejected

- The summary says commit `6c5160b93` "already fixed" the missed batch, while that commit's own message says it closes one path and that the incident's cause is unconfirmed.
  Not raised: the added entry's rationale makes the same claim, and a finding that the answer key states it too strongly is outside this review's subject.
