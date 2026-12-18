```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Lens fix-code-consistency: check the change set for sibling or twin sites left stale.

Sets I checked:
- **F4 (rename):** `TestRunCmd_FocusFlag` survives only in dated research snapshots under `docs/research/speed/**`. They record past runs, so they are not stale references. No live Go code, doc or test refers to the old name.
- **F1 (Long size):** `maxLongBytes` is 2000 (`cmd/lym/clitree_test.go:169`). The fixer's `lym gate test --guards ./internal/shuttlecli ./cmd/lym` passed with 0 failures, so the clitree size check holds.
- **F1/F2/F3 (header move):** `run.go` now carries the skill-loading, retry and anchor lines. `cli.go`'s header no longer describes run-verb behaviour, and the died/api-error sentence is back in the `Long` string. I found no duplicate or twin site left behind.

Throwaway repositories created: none.

Tool calls:
1. grep for `TestRunCmd_FocusFlag` across the repo: my context could not show whether other files refer to the old test name.
2. grep for `maxLongBytes` in `cmd/lym/clitree_test.go`: my context did not show the cap's value or where it is enforced.
