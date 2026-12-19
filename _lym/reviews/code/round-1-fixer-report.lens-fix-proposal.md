```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal: challenged the carried-out proposals of F2–F6.

**LOW. F4's change, the three `writeExecutable` calls in `hookcmd_integration_test.go`.** The proposal stops at one file, and a sibling stub writer keeps the same text-file-busy exposure. At `internal/shuttleengine/claudeengine/statusline_integration_test.go:45`, plain `os.WriteFile(lym, …, 0o755)` sits inside a `t.Parallel()` subtest, and `runHookCommand` then runs that stub. This is the case F4 describes, in the same package, so `writeExecutable(t, lym, …)` applies directly.

Nothing found against the proposals for F2, F3, F5 or F6.

Tool calls:
1. Grep of the package's test files for executable `WriteFile` calls, and of docs and code for the merge and absent-window wording. My context showed only the files the findings named.
2. Read of `statusline_integration_test.go`, to see whether its stub write runs in a parallel subtest. My context did not include that file.
