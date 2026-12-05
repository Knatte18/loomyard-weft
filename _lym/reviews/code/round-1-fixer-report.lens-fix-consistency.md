```yaml
lens: fix-consistency
outcome: reported
```

Task: the fix-consistency lens, checking the change set against its surroundings.

**Finding 1 — LOW**
- **Changed text:** the `TestCSharpFixtures_CompileWithDotnet` doc comment at `cmd/lym/csharpfixtures_integration_test.go:49`.
- **Summary:** F1 left the test's own doc comment stale. It still says "It skips when `dotnet` is not on PATH or has no SDK installed, so a machine without .NET stays green."
- **Evidence:**
  - After the F1 change, `dotnetTargetFramework` calls `t.Fatalf` when `dotnet --version` fails (line 125), so a host with a `dotnet` but no SDK now fails the test instead of skipping it.
  - Only the missing-PATH skip at line 61 remains.
  - The sibling doc comments in the gate package's .NET tests were updated the same way, per the summary's bullet "The doc comments of the tests that use it now say the same".

Nothing else disagrees. The `summary.md` bullets match the code. The `checkCleanedUp` doc matches its body, and the `ramroot_test.go` row matches `empty`.

Tool calls:
1. `grep -n -i "skip|no .NET SDK" cmd/lym/csharpfixtures_integration_test.go`: to find other skip wording in the file. My context held only lines 50–140 of it, so the header comment at line 49 was not visible.

No throwaway repositories created.
