---
round: 2
focus:
  - "In internal/shedverbs/loopwait.go, `deadLoopStop` and its doc comment: for each way a step child can move the status file (skipping gated rows in internal/shedengine/run.go and entry.go, or committing a row's OnDone or OnStuck verdict in run.go, including a verdict routed back to the producer the child started at, and a verdict folded into the previous history entry by `appendOrFold`), does the reported stop name a step as in flight only when that step was started?"
  - "In internal/shedverbs/loopwait_test.go, the in-flight cause table: do the rows build status files that tell a skip-moved file from a verdict-moved one, so that each wording is pinned by a file only its own case produces?"
---
