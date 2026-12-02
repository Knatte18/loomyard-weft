```yaml
lens: fix-affected-set
outcome: reported
```

Task: the F1 fix's affected set, meaning every place that states the `PATTERN-github-auth` pull-request verb list.

No findings.

- `PATTERN.md:29` and the `ghguard_test.go` allowlist entry for `internal/beamcli/` now name `lym beam ready`. The `internal/beamcli/` entry covers every importer of `internal/pullrequest` there: `land.go`, `pr.go` and `deps.go`.
- **LOW, not in the change set:** the guard's failure message at `cmd/lym/ghguard_test.go:154` still reads "only PR-Review, Finalize and pair teardown…". It already omitted `lym beam pr`, so the fix did not make it worse. It is only a hint string.
- The other hits are not stale statements of the constraint. `docs/overview.md:308` describes the package's purpose. `docs/research/*` is a dated snapshot, as is the copy of the `PATTERN-github-auth` bullet in `docs/research/codex/darn-writer/codex-darn-writer-replay-neve-2026-11-15/data/prompt.md`.
- `pattern/PATTERN-github-auth.md` does not exist, so no background file needs the same edit.

Tool calls: 1. A repo-wide grep for the verb-list phrasings, because my context held no other occurrence of the list.

I created no throwaway repositories.
