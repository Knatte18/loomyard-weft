---
round: 1
focus:
  - "internal/dobbyengine/leftover.go and leftover_test.go: does leftoverKind return the landed-style kind only for a halted review whose run view carries the subject-gone fact, and not for a halted review without it, a non-review halted run, or a running review? Do the tests cover each of these cases?"
  - "internal/beamcli/landedpair.go and dobbydeps.go: is the subject-gone fact read through reviewtask.TaskStands at the leftover teardown's backoff, as the Goal states? Check that a transient or failed read is not taken as 'subject gone', and that a review that still stands is never torn down."
  - "internal/beamcli/dobbyleftover_integration_test.go: do the reworked tests still check what they say, with no loosened assertion, and do they exercise the new halted-review path end to end?"
  - "internal/dobbyengine/doc.go, passes.go and internal/battencli/dobbyreads.go: do the comments and doc text match the new behavior and the repository's comment conventions, and does the change touch every call site that builds the run view?"
  - "cmd/lym/filelength_test.go: what does the change to this file do, and is it a loosened limit that the diff does not justify?"
---

Seed rationale: the diff is small and sits in the dobby leftover teardown. The focus targets the gating of the new kind, the source of the subject-gone fact, and test strength. The decision record has empty sections other than the Goal, so scope is judged against the Goal alone.
