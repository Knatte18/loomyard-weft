```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning each finding's own search to check the fix covers every member.

**Findings: none.**

- **F1 (tests of the crash path):** `toolchainCrash`, `markToolchainCrash` and `ToolchainCrash` appear in only these places.
  - `toolchainCrash` has one caller, `farmattempt.go:597`. `TestToolchainCrash` and the new integration row cover it.
  - `markToolchainCrash` has one caller, `farmattempt.go:599`. The deleted unit test left no other reference.
  - The `ToolchainCrash` record field is read in `report.go:249` and written in `farmattempt.go:711`. `report_test.go` covers the reader.
- **F2 (marker and frame matched anywhere in the log):** the only caller of `toolchainCrash` is the one call site, so no other site needed the frame scoping. The new `TestToolchainCrash` row covers the test-binary-fault-then-quoted-frame case.
- **F3 (two no-verdict record shapes):** `OutcomeNoVerdict` is set in two places, `farmattempt.go:710` (`markToolchainCrash`) and `:730` (`noVerdictResult`).
  - Every reader skips no-verdict records before reading counts: `chooser.go:325`, `detachwait.go:58`, `report.go:247`.
  - `markToolchainCrash` clears exactly the fields the review named (counts and `Launches`). I did not compare every other `RunRecord` field that `finishTierRun` sets and `noVerdictResult` leaves empty, such as `GuardKills`, `Failures` and `TrimpathNote`. That goes beyond the review's premise, so it is not a finding.

Calls made:
1. `grep -rn` for `toolchainCrash`, `markToolchainCrash`, `ToolchainCrash` and `TestMarkToolchainCrash` across `.go` and `.md` files. This listed the F1 and F2 call sites and tests, which my context did not hold for files other than the three read.
2. `grep -rn OutcomeNoVerdict` over `internal`, excluding tests. This listed every writer and reader of the no-verdict outcome, which F3's shape-consistency set depends on.

No throwaway repositories created.
