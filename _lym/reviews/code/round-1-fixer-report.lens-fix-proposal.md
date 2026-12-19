```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fix carried out as proposed (F2, F3, F4).

no findings

- **F2:** I built no case where folding the tests breaks or loosens anything.
  - The F2 `fix` text says `TestWaitPIDGone_GivesUpAtCap` carries `//testtiming:keep`. The parent's read shows the keep comment is on `TestWaitParentExit`, which also keeps its own zero-pid and third-poll assertions. The change is unaffected, but the fixer-report should not repeat the claim.
  - `NotAGitRepo` moving from `Execute` with `t.Chdir` to `ExecuteIn` still failed when the parent broke the code.
- **F3:** the rename and the dropped header sentence break nothing.
- **F4:** `strandflow_integration_test.go`'s `fakeExe` is only a path and no script is written there, so it does not belong in the stub-scripts row. The two files now listed cover the stubs the parent's greps found.

No throwaway repositories created.

Tool calls:
1. One grep of `strandflow_integration_test.go` and `realtmux_helper_test.go`: my context did not show whether `strandflow`'s `fakeExe` is written as a script, which row 158 depends on.
