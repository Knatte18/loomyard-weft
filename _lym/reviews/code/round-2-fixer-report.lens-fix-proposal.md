```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F5 and F6 (fix-proposal lens).

**MEDIUM: F5's replacement test leaves the upkeep wiring with no test at any tier.**
- Changed text: `internal/landingshed/finalize_queue_test.go`, `TestQueueUpkeepOrder_BackstopsBeforeItPrunes`, and the summary's Design decisions line "`TestQueueUpkeepOrder_BackstopsBeforeItPrunes` pins that order."
- The case: in `runQueueUpkeep` (`internal/landingshed/finalize_queue.go:35-50`), swap the bodies of `case upkeepBackstop` and `case upkeepPrune`, or delete the `upkeepBackstop` case.
  The new test still passes, because it reads only `queueUpkeepOrder()`.
  The tree then prunes a dead mover's landed run before it gets its landed outcome, so that landing's queue record is lost.
  The rubric counts that as a lost-data case left uncaught.
- Evidence: a grep of the `internal/loomcli` and `internal/landingshed` test files finds no test that calls `runQueueUpkeep`.
  The `Backstop` hits in `internal/loomcli` are seam-registry and `landingdeps` population checks only, and none drives the order.
  The summary's "Given up, with no test over real git left" paragraph does not list this dispatch.
  The review says D4 accepts the loss, but the change description does not record it.
  A reader of the summary would take "pins that order" to cover the order the run actually follows.
- A close that stays inside D3: add "the upkeep order's dispatch in `runQueueUpkeep`" to the summary's Given-up list, so the accepted loss is stated where the summary claims what is covered.

**F6:** no findings. The entry 1705 equals `wc -l internal/landingshed/finalize.go`, F5 left `finalize.go` untouched, and tier0 `TestFileLength` passed.

Throwaway repositories created: none.
Tool calls:
- One call read `runQueueUpkeep`'s body, because my context showed only lines 27-32 of `finalize_queue.go`. The same call grepped the test files for callers of `runQueueUpkeep` and `Backstop`, which my context did not hold.
