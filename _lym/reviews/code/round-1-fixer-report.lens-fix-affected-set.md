```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of the sets behind F1 (skip wordings), F2 and F5 (tool-skip sites) and F6 (merged fields).

No findings.

- **F1:** I grepped every `t.Skip` and `t.Skipf` line in the repository's tests that mentions PATH. The widened `missingToolSkip` matches each wording with a missing program: `not on PATH`, `not found on PATH`, `not found in PATH`, `no <x> on PATH`, `no <x> binary on PATH` and `no bash found on PATH`. `pwsh not found at %s` names a path, not the PATH, so leaving it out is correct.
- **F2 and F5:** every use of `toolSkips` and `toolSkipLine` in non-test code is at `farmroute.go:308`, `run.go:785-786` and `run.go:805`. The `farmRerunCause` guard, the new `toolSkipLine` signature and its one caller are all consistent.
- **F6:** `mergeCopies` is the only place that merges per-copy `tierResult` fields. `toolSkips` now sits beside `unparsed` (`copies.go:133-134`), so no sibling merge was left out.

Calls made:
1. A grep of `t.Skip` and `t.Skipf` lines mentioning PATH across `internal/**/*_test.go`, to list every wording the repository's tests print. My context held only the review's sample.
2. A grep of `unparsed`, `toolSkips` and `toolSkipLine` in `internal/gatecli` non-test files, to find sibling merge and use sites. My context held no whole-package search.

No throwaway repositories created.
