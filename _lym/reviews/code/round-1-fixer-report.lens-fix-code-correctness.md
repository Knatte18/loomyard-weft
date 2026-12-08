```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

no findings

- `hubOfWorkingDir`: a subdirectory of a worktree now returns the anchor gate's own refusal, which names the directory to `cd` to. Other `lymcwd.Resolve` errors keep the appended way forward, and success is unchanged, since `errors.As` on a nil error is false.
- `hostInputs` with `p.grantsFile()`: a write grant on the file is now refused. Any grant on a directory above it already met `p.areaFile()`, so no start that was valid before is newly refused for a directory grant.
- `grantsFileWayForward` as a `var`: it builds the same string from constants, and its uses only format it with `%s`.
- The changed tests: the parent's break run shows each failing, at `area_test.go:871`, `cli_test.go:288` and `cli_test.go:301`. The three deliberate breaks were restored, and `git status` was clean afterwards.

Further tool calls: none.
