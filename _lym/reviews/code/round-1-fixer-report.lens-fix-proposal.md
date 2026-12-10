```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I checked whether F1's proposal is itself wrong. The proposal was to parse the non-test files of `internal/gitexec` and require a `bannedTokens` entry for each exported, receiverless `Run*` function.

**LOW.** The proposal covers less than the old prefix ban did.
- **Changed text:** `cmd/lym/tierpurity_test.go`, the `gitexecRunFunctions` filter: skip `_test.go` files, keep `*ast.FuncDecl` with no receiver.
- **Summary:** two kinds of export start with "Run" and still escape. Before this change, the substring token `gitexec.Run` caught both.
- **Case 1:** a test-only helper in `internal/gitexec/export_test.go` such as `RunForTest`. The package already exports many `...ForTest` hooks there. A tier-0 external test in `internal/gitexec` could call `gitexec.RunForTest` and start git. Because the scan skips `_test.go` files, the check never asks for its token.
- **Case 2:** an exported package-level function variable, such as `var RunQuiet = ...`. It is a `GenDecl`, not a `FuncDecl`, so the check misses it.
- **Evidence:** the external call counts in the repository show test hooks reached as `gitexec.Set...ForTest` and `gitexec.ArmDefaultDeadlineForTest`. No `Run*` hook or variable exists today, so no verdict changes now. The review's claim of "every gitexec.Run* function by construction" holds only for `FuncDecl`s in non-test files.

There is no other breakage:
- Every `Run*` export today (`Run`, `RunGit`, `RunStdin`, `RunWithin`, `RunWithEnv`) has a token.
- Spawning exports that don't start with "Run" (`VersionLine`, `CheckFloor`) were never banned before either, so the fix made nothing worse there.

I created no throwaway repository.

Tool calls:
- One grep listed `internal/gitexec`'s exported declarations and counted the `gitexec.*` names used across the repository. My context lacked the package's full export list and the names of its test hooks.
