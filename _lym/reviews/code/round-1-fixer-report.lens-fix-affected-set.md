```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F4: no `lym reed window <worktree>` remains in any `.md` or `.go` file. The fixer changed `docs/overview.md` and `_lym/landing/summary.md`.
- F3: no text still calls `--placement` required. The only match is an unrelated line in `internal/dobbyengine/reinterpret.go`. The `areacli` and `areaengine` package docs have no such phrase. The `Use` line and the summary were updated.
- F1 and F2 are single-site findings with no wider set to cover.

Tool calls:
1. Grepped `.md` and `.go` files for `reed window <worktree>` to find any site the F4 fix missed. My context holds only the two files the fixer edited, not the whole repository.
2. Grepped `internal`, `docs` and `_lym/landing` for "required" next to `--placement` or `placement` to find any F3 doc or help text still calling the flag required. My context holds only `placewindow.go` and the summary, not the other docs.

No throwaway repositories were created.
