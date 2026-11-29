```yaml
lens: fix-consistency
outcome: reported
```

Checked the agreement of the change set with the docs, comments, specs and sibling code around it.

- **LOW**: `internal/gateslot/config.go`, the comment on `scoperRedFirstMode`.
  The comment is stale: the table now also defines which scopers are valid, but it still says only "how the red-first check runs its changed tests".
  Evidence: `decodeConfig` now validates with `if _, known := scoperRedFirstMode[file.Scoper]; !known`, while the comment reads "scoperRedFirstMode says, per scoper, how the red-first check runs its changed tests." A reader adding or removing a row would not know it changes what `gate.scoper` accepts.
- **LOW**: `internal/buildcache/gotrim_test.go`, the file header.
  It says it covers "which files of a Go build cache the go row's trim counts and removes", but the trim and the seeded table now also cover directory entries (cached executables).
  The package doc, the `trimGoCache` doc and the change description were all moved to "entries"; this header was not.

I found no other disagreement. `docs/overview.md` (the `internal/buildcache` row and the cleanup paragraph), `internal/cleanupcli/doc.go`, the run log section of `internal/gateslot/doc.go`, the cleanup help and `_lym/landing/summary.md` still hold. The remaining `go` and `dotnet` text near `cfg.Scoper` is message prose, not a comparison.

Tool calls:
1. Read `internal/cleanupcli/doc.go`, both test mains and a repo-wide grep for mentions of the build cache and the sweep: my context lacked the sibling docs.
2. Ran a diff stat, a grep for remaining scoper literals and `git status`: my context lacked the state after the edits.
3. Grepped the run log section of `internal/gateslot/doc.go` and the scoper mentions in the config template: my context had not shown them.
