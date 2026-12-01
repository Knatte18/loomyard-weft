Task: check commit 18c2d61de (drops the engine's `DeriveWarpName` delegate) for stale siblings and unchanged twins.

No findings.

- No reference to `fabricengine.DeriveWarpName` or a bare `DeriveWarpName(` is left in the repository, outside `_lym` and `.lym`. The remaining hits are the `fabriccore` definition, its test, and two research data files (`tests.tsv`, `gitprocs.tsv`) that are measurement records.
- `clone.go` still uses `fabriccore` elsewhere (14 uses, per the fixer's earlier count), so its import stays valid.
- The commit touches 5 files, and the fixer's gate run on `./internal/fabricengine` and `./internal/fabriccore` passed.

Throwaway repositories created: none.

Tool calls:
1. Bash: grepped the repository for any remaining `DeriveWarpName` reference, and ran `git show --stat` on the commit. My context held neither the full set of references nor the commit's file list.
