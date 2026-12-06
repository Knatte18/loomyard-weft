---
round: 2
focus:
  - "In `internal/battencli/overviewweave.go`, `weaverAgents`: settle whether each Weaver attempt gets its own session when sequential attempts and batches reuse one strand name, and whether any session can serve two attempts or be summed twice in the batch and total token figures."
  - "In `internal/battencli/overviewweave.go`, `websterAgents` and `batchForks`: settle which agent carries a batch's terminal status when a batch of kind `fork` holds recovery sessions and a later fork, and whether agents are listed in start order."
  - "In `internal/battencli/overviewweave.go`, `websterAgents`: settle whether the master line's time and tokens include master sessions that preceded a respawn."
  - "In `internal/battencli/overviewweave.go`, `weaveSessions.parse`: settle whether a session that is not named live but waits on a running subagent keeps showing stale tokens."
  - "In `internal/battencli/overviewweave_test.go`: settle whether any test hand-writes another module's state, records or session reads, or adds a fake of a reader that production fills, against PATTERN-test-stand-ins, and whether the tests cover the changed behaviour broadly rather than per helper."
  - "In `_lym/landing/summary.md` and `docs/overview.md`: settle whether each claim about what `lym beam status` and the runs strand draw matches the batch lines the diff produces."
---

Round 2 reviews the whole range again, with these questions as the starting points.
