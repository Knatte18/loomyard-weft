```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round-1 change set.

**LOW: stale twin of F4.**
- Text: `internal/landingshed/verifygate_test.go:392`, in the `TestVerifyGate_RerunsATestFailureOnce` doc comment: "A failure whose tests cannot run alone is judged with no rerun, so the whole call never runs twice."
- Problem: F4 replaced the same over-broad claim in `doc.go:136` and the `rerunTestFailure` doc with "a test failure never runs the whole verify ... twice". Line 392 is the same claim, and the comment's next sentence (line 393) says a gate-config-refused call runs once more. The reviewer's reason for F4 applies here too, and the fix left this comment as it was.
- Evidence: the F4 fix changed only `doc.go` and `verifygate.go`. The test comment still says "the whole call never runs twice".
- Suggested wording: "...so a test failure never runs the whole call twice."

Everything else I checked agrees with the change:
- Every caller of `failedTestsRun`, `failedTestsProbe`, `repeatsFailure` and `gateChainCommit` uses the new signatures. `rerunTestFailure` discards the new `tests` return, and the initial chain gate call passes `testsProbe{}`.
- The `bisectBatch`, `gateChainCommit`, `repeatsFailure` and `failedTestsProbe` doc comments match the new behaviour.
- The `doc.go` and `PATTERN-gate-slot.md` text agrees with the code.
- No other doc in `internal/landingshed` or `pattern` states a never-twice or probe rule that went stale.

Tool calls:
1. `grep` for "never runs", "runs twice", "whole call never" and "probe" across non-test `.go` and `.md` files in `internal/landingshed` and `pattern`. My context did not hold those sibling docs.

No throwaway repositories created.
