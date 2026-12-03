```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set for stale twins (docs, comments, cross-references) under the consistency lens.

No findings.

- `internal/gatecli/doc.go` (re-run, listen host, candidates) agrees with `docs/gate-farm.md:86-88` and with `pickListenAddress` and `farmCandidates`.
- `internal/gitrepo/doc.go:135` describes `WorktreeChanges` generically and is still true.
- `maxPackBytes` has no remaining references after the move to `farmwire.MaxPackBytes`.
- The `release` signature change reaches its one other caller, the `release` closure in `internal/farmserve/runsession_integration_linux_test.go`.
- No other doc or header still says one run per lease, or that the budget re-run takes local slots.

No throwaway repositories created.

Tool calls:
1. `grep` over docs, the package docs and `PATTERN*` for stale phrases (`takes the tier's slots`, `wildcard host`, `lease and its run`, `maxPackBytes`, `budget re-run`), plus a search for `WorktreeChanges` references. My context lacked every file outside the ones the fixer edited.
2. `grep` of `internal/gitrepo/doc.go`, `cmd/lym/gitrepoboundary_test.go` and `docs/gate-farm.md`, to check the `WorktreeChanges` description and the farm doc's listen and re-run text.
