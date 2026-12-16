```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs and finding sets.

Findings whose set I left unchecked: none. F4, F8 and F9 I checked from context only, with no new search.

1. **LOW: `lymdirs.ShedDirName` move (F10).** `shedrun/doc.go` and `battencli/paths.go` now say shedrun is the sole *builder* of the `shed` paths, but two twins still call it the sole *declarer*, which is now false:
   - `docs/overview.md:2133`: "`internal/shedrun` is the sole declarer of the `shed` run-directory path segment."
   - `pattern/PATTERN-shed-driver.md:131`: "`internal/shedrun` is the sole declarer of the `shed` path segment and the run-id vocabulary."

2. **LOW: `drift defer` sandbox admission (F1).** The places that list what a sandbox owner's run session may write still omit deferring a drift baseline:
   - `internal/sandboxhub/doc.go`, `# The permit`: "Such a write is one a run session is otherwise refused there: writing its hub-wide config, creating tasks on its board, or pausing, resuming or reviving its runs."
   - `internal/creelconfig/template.yaml:5`, the `sandbox_hubs` comment, which gives the same list to whoever sets the key.
   - `docs/overview.md:436`, the `internal/sandboxhub/` tree line, which gives the same list.

Tool calls:
- Grep for `drift defer`, `RunMayWrite` and "sole declarer" across code, docs and patterns: context held no repo-wide cross-references.
- Read `internal/sandboxhub/doc.go`: it was not in context.
- Grep for config-key literals and cap or env symbol names in `sandboxcli` and `sandboxhub` (F2, F11): needed to rerun those searches after the edits.
- Grep for remaining `.lym` subdirectory literals (F10): needed to rerun that search after the edits.
- Grep of `creelconfig/template.yaml`, `docs/overview.md` and `pattern` for `sandbox_hubs`: the template and these doc lines were not in context.
