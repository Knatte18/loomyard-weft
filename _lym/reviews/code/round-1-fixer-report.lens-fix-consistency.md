```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set for consistency with its surroundings (the `fix-consistency` lens).

no findings

Checked:
- `markToolchainCrash`'s doc now says "no test count", which matches `noVerdictResult`'s "no test count and no failed test".
- The `toolchainCrash` doc says "whose own trace holds a stack frame", and the code now scopes the frame check to that trace.
- The prose in `internal/gateslot/doc.go:221`, `internal/gatecli/doc.go:862`, `internal/gatecli/farmdoc.go:156` and `internal/gatecli/report.go:209` only says the record carries `toolchain_crash` and counts in `toolchain_crashes`. None of it describes the log match or the test counts, so none is stale.
- `internal/gatecli/report.go:249` reads `ToolchainCrash` only, so zeroing the counts does not change the report.
- Nothing else references `TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode`.

Tool calls (1):
1. A grep across non-test `.go` and `.md` files for toolchain-crash wording, to find docs and readers that repeat the changed behaviour. My context held only the gatecli files the fixer read.

I created no throwaway repositories.
