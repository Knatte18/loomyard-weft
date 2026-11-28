---
round: 4
focus:
  - "`_lym/plan/07-finalize-queue-entry.md` and the cards that plan landing-queue tests after it (cards 9 and 10): for each planned test, fixture, seam fill, closure and injected failure, does it stand in for another repository module's state, records, config or output, against `PATTERN-test-stand-ins`? Where a card says a test drives the real module, check in the code that the named exported route exists, is reachable from the test's package at the stated tier, and can produce the row's state, including any read of `PullRequest.Mode`."
  - "Cards 7, 9 and 10 rows that need an agent session turn (conflict resolution, a needed session, a failing-gate fixer, a running fixer, a conflicting fast-forward): how is each driven or dropped, and is it admissible under `PATTERN-test-stand-ins`? Check that every acceptance criterion of Decisions D7 and D8 in `_lym/discussion/decision-record.md` is still carried by a card, or that its drop or exception is recorded there."
  - "`_lym/plan/05-finalize-lock-free-merge.md`: with the lost-race condition removed, which existing tests that leave `FinalizeLostRaces` zero now run the lock-free merge? `newFinalizeAt` in `internal/landingshed/finalize_integration_test.go` is one such site, and `landingshed.NewTestDeps` supplies a literal `parent-tip` that may reach `parentMergeTip`. Settle whether those tests still pass, and whether the card's targets and ImpactSummary cover the ones that do not."
---

The third entry covers a point read in the code and not run.
