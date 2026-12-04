# A deliberate skip in a self-test sends every farm tier2 run back to Neve

`farm-skip-selftest-fallback` · Task · bug, gate, farm · running · Code-Burler-Review

## Seen

Every tier2 finalize verify placed on the farm runs there for about 2.5 minutes, then is placed again on Neve and runs whole there.
The trace of `intake-real-issue-filter` (2026-12-04 13:24) gives the cause:

```
machine=local cause="skipped 1 test for a program not on the PATH (first github.com/Knatte18/loomyard/internal/testkit/llmkit TestClaude/neither_skips/inner: llmkit_test.go:47: LLMKIT_TEST_CLAUDE is unset and claude is not on PATH) on the farm"
```

`TestClaude/neither_skips/inner` in `internal/testkit/llmkit/llmkit_test.go` skips on purpose:
it tests that `llmkit.Claude` skips when the program is missing, with `PATH` set to an empty temporary directory.
The farm's skip check reads that deliberate skip as a program the farm lacks, and sends the whole tier back to the local machine.
Since llmkit is in every full tier2 run, no tier2 landing verify ever finishes on the farm, and landing pays for the farm attempt and the local run.

## Fix

The farm's missing-program skip check must not count a skip a test provokes on purpose.
Either the check ignores a skip under a test that itself passed and asserted the skip (an inner subtest of a passing parent),
or the llmkit self-test gives its provoked skip a form the check does not match.
Pick the one that keeps the check honest for real missing programs, such as `claude` in a tier that needs it.

## Done when

A full tier2 run on the farm with llmkit in its targets finishes on the farm, with no local re-run, while a real skip for a missing program still sends the tier back.
