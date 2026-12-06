---
round: 3
focus:
  - "internal/battencli/dobbyreads.go#HubSlots: does the loop decide which runs hold a slot inside a pure function of already-read facts, with the reads (entry, run state, driver lock, owner, parked judgment) kept in HubSlots, and does a tier0 table in internal/battencli/hubslots_test.go pin that function's rows from literals?"
  - "internal/battencli/hubslots_test.go: after any extraction, does TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone keep one counting and one leave-out row over the temp-dir prime without duplicating the pure table?"
  - "_lym/landing/summary.md: does every timing figure it offers for the final tree come with a command that reached the changed path, and does it state honestly whether the 10 s tier1 target is met?"
  - "internal/battencli/hubtemplates_integration_test.go:26, internal/battencli/teardownpush_integration_test.go:192 and _lym/landing/summary.md: do the comments and the summary on the serial phase's templates match the serial tests that copy a template, including the test that calls t.Setenv and copies beamTemplate through noticeHub, and carry no count?"
---

Focus restates the sites; the reviewer reads the diff and the summary for the rest.
