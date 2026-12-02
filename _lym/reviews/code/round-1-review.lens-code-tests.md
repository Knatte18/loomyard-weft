```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag narrow tests a broad one could hold.

**Per behaviour, the test that pins it**

- **`sessionKind` order: row name, then role (`orch` for an orch), then config role, then `session`.** Pinned by the new `TestSessionKind` (`internal/shuttleengine/claudeengine/statusline_test.go:12`). The role-only branch is also pinned at the public surface by `TestOpenLaunch` (`command_test.go:773`, `--kind 'explore'`). The no-name branch is pinned by `TestPrepare_ExportsTheResolvedAccount` (`accountenv_test.go:235`, `--kind 'session'`).
- **`Prepare` passes `spec.RowName` into the status line.** No test. Not critical: a break only coarsens how usage is grouped. It lands no wrong code, loses no data and corrupts no run state.
- **`seatengine.Table.RowName` copied into every seat's spec (`prompt.go:261`).** No test. Not critical, same reason.
- **Multi-LLM producer names its table for its row (`multillm.go:130`).** Pinned by `TestMultiLLMProducer_ProbesBeforeArchiving` (`multillm_test.go:127-131`). The diff tightens that assertion; it loosens nothing.
- **Burler halves, bouncer seed/judge/verify, landing fixer/fix review/ahead-align, tackler, gate fixer, weaver attempts and verify fixer carrying `RowName`.** No test. Not critical: each only sets the kind label.
- **Webster `State.MasterRow` written at the Master spawn and read by recover-batch, fix-plan and fix-verify.** No test. Not critical: the field is `omitempty`, so an old state reads as empty, and a wrong value only mislabels the kind. No record or run state is corrupted.

No critical behaviour lacks a test, so there is no missing-test finding.

**Findings**

1. **LOW, consistency, `internal/shuttleengine/claudeengine/statusline_test.go:12` (`TestSessionKind`).** This is a narrow per-helper test that a broad public-surface test could hold.
   - **Evidence of overlap:** rows `AnOrchRecordsItsRole` and `ARoleWinsOverTheConfigRole` repeat the role branch that `TestOpenLaunch` already pins (`command_test.go:773`). Row `NoNameIsASession` repeats the branch that `TestPrepare_ExportsTheResolvedAccount` already pins (`accountenv_test.go:235`).
   - **What only it covers:** the row-name precedence, through the unexported helper, which leaves the `Prepare` wiring (`claudeengine.go:297`) untested.
   - **Fix:** drop `TestSessionKind`. Add one case to `TestPrepare_ExportsTheResolvedAccount` whose spec sets `RowName: "Darn-Write"` and `Role: "darn"` and asserts `--kind 'Darn-Write'`. That pins both the order and the wiring.

**Tool calls**

1. Read `command_test.go:740-780` and `accountenv_test.go:205-240`, plus the list of test functions in both files. My context showed only grep hits for the existing `--kind` assertions, not which tests hold them or what they drive.

I created no throwaway repositories.
