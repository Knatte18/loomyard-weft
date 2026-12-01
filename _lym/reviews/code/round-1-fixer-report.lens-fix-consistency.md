```yaml
lens: fix-consistency
outcome: reported
```

I checked the change set for agreement with its surroundings. I found no leftover references to the removed names (`tierExitCodeOf`, `attemptExitCode`, `crashSignals`, `WithTestCacheOff`, `runnerMode`) in `internal`, `cmd`, `pattern`, `tools` or the markdown outside `docs/research`.

Findings:

1. **LOW:** `internal/gitrepo/doc.go`, `HasUncommittedChanges`. This new local read runs the git CLI, but the package doc does not say why go-git can't do it.
   - The "Two backends" section says local reads go through go-git.
   - Its list of reasons for CLI-bound methods does not include go-git status ignoring `core.excludesFile`.
   - `PATTERN-gitrepo-client-boundary` also has "in `internal/gitrepo`, local reads via `readGoGit` and `dotgit`".
   - The reason appears only on the method ("so every ignore file git reads applies") and in the commit trailer.
2. **LOW:** `internal/gitrepo/treestream_integration_test.go`, file header. It still says it covers `WriteWorktreeTar`, `ExcludePatterns` and `InitEmpty`, but it now also covers `HasUncommittedChanges`.
3. **LOW:** `internal/gatecli/run.go`, `execution.report`, rerun after a farm attempt. The record and the summary line now disagree about the rerun's wait.
   - The record carries the local slot wait from `result.rerunWait`.
   - `shown` is copied before that override, so the rerun's summary line shows only the farm wait.
   - The sibling text says "The summary line shows the wait the call spent on the tier's slots, a rerun's line included", and `doc.go` says "`wait` is the tier's wait for its gate slots, on the line of a rerun too". The local slot wait of a farm rerun is missing from that line.

Tool calls:
- `git grep` for removed names and rerun-wait wording: the output was too large to be usable, and my context did not show repo-wide references.
- `PATTERN-gitrepo-client-boundary.md` plus a doc grep for exclude, farm and `slot_free` wording: the pattern file and `docs/overview.md` were not in context.
- Narrowed `git grep`, excluding `docs/research`: this redid the first search, whose output was unreadable.
