```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1–F4's fixes cover every member of the set each finding rests on.

**Unchecked findings:** none. F5 is a decision finding and was not changed.

**Finding (LOW)**
- **Changed text:** the new subtest "a base git cannot read is an error envelope" in `internal/loomcli/linttiers_integration_test.go` (F4).
- **Summary:** F4's fix covers only one of the two `Lint` error returns the review names.
- **Evidence:** F4's Issue names both "the `ChangedPaths` error and a wrapped read error". The new subtest drives only the first, through `--base no-such-revision`. No test reaches `fmt.Errorf("tierlint: read %s: %w", ...)` in `internal/tierlint/lint.go`: `lint_integration_test.go` expects `err == nil` on every row.
- **Reachability:** the review's `fix` key asked only for the first. By reasoning, not run, an untracked `x_test.go` symlink that points at a directory would be listed by git and would fail `os.ReadFile`.

**Other sets, covered**
- **F3:** `tierlint`'s `skippedDirNames` holds the same names as `scankit`'s `skipDirNames`, and both apply the `testdata` substring rule. No tracked `_test.go` sits under any of those directories.
- **F2:** config load is the one place that accepts lint names. The load row now includes `tiers`, and the unknown-lint row already expects "comments, pattern or tiers".
- **F1:** nothing in `loomshed` calls `tierlint`, so the third-caller sentence belongs only to the pattern pair.

**Tool calls** (5)
- `git grep` for the skip-directory names: my context had only `scankit`'s copy, not any other.
- `git grep` for `tiers` lint sites with a `':!_lym'` pathspec: it failed on pathspec syntax and returned nothing.
- The same `git grep` limited to `*.go`, `*.md` and `*.yaml`: callers of `tierlint` and the lint names were not in context.
- `git grep` for the whole-tree guard's call, plus `git ls-files` for test files under the skipped directories: neither the guard nor the tracked file list was in context.
- `git grep` of `docs/overview.md` and related docs: their `tiers` lint text was not in context.
