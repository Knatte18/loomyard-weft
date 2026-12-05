# The parent lock grants a later waiter before the first one

`parent-lock-grant-order` · Task · bug, batten, landing · running · Code-Burler-Review

## Seen (board tidy, 2026-12-05)

`landing-batch-misses-waiter` (`6c5160b93`) let a run with a verified fixer change lead a landing batch.
The incident's cause is not confirmed, and the parent lock's grant order is unchanged:
a waiter queued first got the lock second.
`lym report landed --slug landing-batch-misses-waiter --extract` prints its record and landing summary.

## Idea

Grant the parent lock in queue order, so the first waiter gets it first, with a test that queues two waiters and shows the order.
Confirm the incident's cause from its logs before the fix, and name it in the change.
