```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 change set for agreement with its surroundings and that it covers every member of F1's set.

Sets left unchecked: none. F1's set is covered: all `CardTargetDirs` callers pass a file check, and all `SizeSource` implementers (`diskSizes`, `fakeSizes`, `linesSizes`, `treeSizes`) have `IsFile`.

Findings:

- **LOW**, `internal/batcher/estimate.go`, `diskSizes` type comment. It still says it "reads line counts and test-file lists from the worktree directory at root", but the type now also answers `IsFile`.
- **LOW**, `internal/batcher/estimate_test.go`, `TestDiskSizes` doc comment. It lists the line-count and test-file assertions but not the new `IsFile` ones.
- **LOW**, `_lym/landing/summary.md`, `**Blast radius:** planparser`. The change now also touches `internal/batcher` (the `SizeSource` interface gains a method) and `tools/tokencount`, and the line was left as it was, although the same file's body now says `SizeSource` gains `IsFile`.

Tool calls:

- `git grep` with the `':!_lym'` exclude: failed on the pathspec syntax and read nothing.
- `git grep` for `CardTargetDirs`, `SizeSource`, `treeSizes` and related terms: reran F1's set search across the repo, since my context held no search of docs, specs or `tools` for them.
