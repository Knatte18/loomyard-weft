```yaml
lens: fix-consistency
outcome: reported
```

No findings.

The twins are consistent with the fixes:
- No text under `docs`, `internal` or `_lym/landing` still calls `--placement` required.
- No `reed window <worktree>` is left.
- `internal/areacli/doc.go:55` says the supervisor hands the child the mode, which still holds with the default.
- `hostexits.go:66` still always passes `--placement`, so the optional flag only matters for an older supervisor.
- The Merge danger door is now `one-way`, the `summary.md` flag text says optional, and `validate-description` returned ok.
- The `summary.md` Tests section is not stale. Its `TestHostWindow` line still holds, though it doesn't mention the new subtest.

Throwaway repositories created: none.

Tool calls:
1. grep over `doc.go`, `hostexits.go` and `inside.go` for placement flag mentions, plus the repo-wide `required --placement` and `reed window <worktree>` patterns. My context lacked those twin files and the other docs.
