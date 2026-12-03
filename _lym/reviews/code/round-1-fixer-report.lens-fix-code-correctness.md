```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F4 change set. I found one BLOCKING and one LOW.

**1. BLOCKING: `walk.go` `!hubWideSkipped` passed as `listCommitted`. A hub-wide step that ran does not mean the list is committed, so F1's defect still ships in the common dirty-board case.**
- A dirty board skips the pull only when a fast-forward or replay fails. `internal/fabriccore/boltpull.go:92-97` returns with no action when there is no upstream (`!facts.HasUpstream`) or nothing is behind (`len(facts.Behind) == 0`). `BoltPullVerdict` then reports no skip, and `BoltSkipDirty` arises only at `:152-161`. `PullThenCommitWritten` has no dirty check of its own.
- Concrete input: the committed `claude.yaml` lists `[A]`, an uncommitted edit lists `[A, C]`, the prime's `beam.yaml` has `account: 3`, no board entry holds a legacy value, and the board has nothing behind.
- The hub-wide step runs. `addRenamedAccountLetters` (`internal/hubreconcile/accountletters.go`) reads the working list, finds `C`, adds nothing and returns no path. Unless the reconcile itself rewrote `claude.yaml`, the file is not in `written` and stays uncommitted.
- `hubWideSkipped` is false, so `listCommitted` is true and the prime commits `account: C` while the board's committed list lacks `C`.
- `carryMovedRunSettings` also reads the working list, so an entry `account` can be renamed to `C` the same way.
- The text the fix added or kept claims otherwise: the `reconcileWorktree` doc ("every number while listCommitted is false, since the list on disk may then differ"), `hubreconcile/doc.go`, the PATTERN sentence ("a rename whose letter the committed list lacks waits") and `_lym/landing/summary.md`.
- The new test misses this case: its dirty-list walk is also skipped by an unreachable remote, and its second walk first runs `git checkout --` on `claude.yaml`. With the remote removed and the edit left in place, the prime would be renamed.
- A fix needs to judge the committed list itself, for example by reading `claude.yaml` at the board's HEAD, or by holding while that file differs from HEAD. It should not infer this from the skip flag.

**2. LOW: the `reconcileWorktree` doc says a held number leaves the worktree "reported skipped so a later walk renames it". That does not hold for the pair call, which now holds every number.**
- `reconcilePair` discards `skipped` (`_, _, err :=`) and touches no stamp. With a current stamp, `ensure` returns early, so no walk renames the number until the next build, even when the committed list holds the letter.
- The value still loads as before. `hubreconcile/doc.go` says "The pair call runs no hub-wide write, so it renames no number" but not that nothing retries.

Otherwise no findings. The only production caller of `RenameWorktreeValues` and the test caller match the new signature, the three `reconcileWorktree` call sites pass the new argument, and the new unit row and `run_settings` assertion fail with their code broken, as the gate runs showed.

Extra tool calls (my context lacked each):
1. `grep` for the pull and skip functions in `internal/fabricengine`: bolt pull code had not been read.
2. `sed` of `bolt.go:185-470` plus a `BoltSkipDirty` grep: needed to see `PullThenCommitWritten` and `runPull`.
3. `grep` for the pull rule in `internal/fabriccore`: needed to see when the dirty skip arises.
4. `cat accountletters.go` and `grep` of `judgeWrittenPaths`: needed to see whether an uncommitted list gets committed.

I created no throwaway repository.
