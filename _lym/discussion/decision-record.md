## Goal

```markdown
## Seen (board tidy, 2026-12-05)

`landing-batch-misses-waiter` (`6c5160b93`) let a run with a verified fixer change lead a landing batch.
The incident's cause is not confirmed, and the parent lock's grant order is unchanged:
a waiter queued first got the lock second.
`lym report landed --slug landing-batch-misses-waiter --extract` prints its record and landing summary.

## Idea

Grant the parent lock in queue order, so the first waiter gets it first, with a test that queues two waiters and shows the order.
Confirm the incident's cause from its logs before the fix, and name it in the change.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No bug fixed: the parent lock grants in queue order

Decision: The archived logs of 2026-12-04 show farm-compiler-crash-as-failure queued at 13:35:07 and was granted first at 13:40:56, before farm-skip-selftest-fallback, which queued at 13:40:53. The lock granted in queue order, and TestTryAcquire_GrantsWaitersInTicketOrderSkippingDeadOnes already covers the order. The run lands no code; its change description is a stop report naming this evidence.

Rationale: The entry read the first waiter's grant time as its queue time; the incident's real cost, the missed batch, was fixed by landing-batch-misses-waiter.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
