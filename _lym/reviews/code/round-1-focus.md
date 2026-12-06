---
round: 1
focus:
  - "internal/battencli/dobbyreads.go and dobbyruns_integration_test.go: the diff removes production code and a test's setup; settle whether the catch-up reads keep their behaviour and error handling when run in parallel."
  - "internal/battencli/runviewstatus.go (new): settle whether it is production code the task licenses and whether its decisions match what the old integration tests pinned."
  - "internal/battencli/hubslots_integration_test.go against hubslots_test.go: settle whether every assertion the integration test lost is held by a tier0 row at least as strict, and whether any assertion was loosened without a Loosened-Check trailer."
  - "internal/battencli/hubtemplates_integration_test.go and the callers in the other *_integration_test.go files: settle whether copied hub templates are isolated between tests (no shared mutable state, correct cleanup, safe under parallel runs)."
  - "Test economy: settle whether the new tier0 tests duplicate coverage of existing tests, or assert values computed by the code under test."
  - "Change description and commit messages: settle whether the before and after tier0 and tier1 figures the task asks for appear, with two runs each, from the current code."
---

Scope is the decision record's Goal alone: a speed rewrite of `internal/battencli` tests that keeps every pinned behaviour covered.
