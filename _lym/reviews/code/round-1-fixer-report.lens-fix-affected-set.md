```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

The Windows skip at `internal/reedengine/bindings_test.go:253` was already there at the base. That file's diff is a header-comment change only, so it is not part of this change set.

Set checks for each finding whose premise is a set:
- **F11 and F12:** the remaining `TestSmokeLifecycle` mentions are all under `docs/` (benchmarks, research reports, `tests.tsv` data). They record past measurement runs and are not live references.
- **F1 and F2:** the changed test files have no other `t.Skip` behind a Windows check. The only skip is the pre-existing `bindings_test.go:253`.
- **F10 and F13:** the deleted test names (`TestDown_ListsEveryWindowsPanesOverACorruptState`, `TestMarkOwnWindowLocked`, the old split-join names) appear in `docs/` data only. No source, comment or `SANDBOX` doc names them.

Findings I left unchecked: F3, F5, F6, F8 and F9, because their premises are not sets. F4 is a `decision`-class finding held by the parent.

Calls I made:
1. `grep` for `TestSmokeLifecycle` outside `_lym`, `.lym` and `.git`, plus Windows-skip greps over the changed test files and a stale-name grep. My context lacked a repo-wide search for these sets.
2. `git diff` of `bindings_test.go` plus a source-only grep for the removed test names, to confirm the skip is not part of this change set and that no live reference to a removed name remains.

I created no throwaway repositories.
