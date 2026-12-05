```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I tried to build a case against each proposal that was applied as written (F1, F3, F4) and could not.

- **F3, default `same`:** A supervisor on the old binary cannot carry `window_placement: off`, because `KnownFields(true)` makes that binary refuse the area file. So defaulting to `same` for a call without `--placement` never overrides an operator's `off`.
- **F3, stale docs:** Nothing in `internal/areacli` or `docs` (outside `docs/research`) still calls `--placement` required.
- **F1:** The subtest asserts both `Mode` and `ModeOf`, and the fixer's own run failed it with the mode forced to `off`.
- **F4:** The `<worktree-dir>` wording matches the `Use` line the review cites at `internal/reedcli/window.go:127`.

Tool calls (1 of 6):
1. `grep` for `--placement` and "required" in `internal/areacli` and `docs`. My context did not hold the other places that might still describe the flag as required.

I created no throwaway repositories.
