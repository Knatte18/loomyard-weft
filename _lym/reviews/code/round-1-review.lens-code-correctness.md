```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes, with concrete inputs and failure cases.

**Cases run**

- **`Board.commitBoardFiles`** (`internal/boardengine/board.go`):
  - No board file is uncommitted, so `owned` is empty. `CommitPathsHeld` gets an empty `Stage` and returns `"", false, nil` with no commit. Correct.
  - A rename moves a decision record. The old path shows as deleted and the new one as untracked, and both are claimed. The new path is on disk, so it is staged. The old path is in `HEAD`, so its deletion is staged. Correct.
  - Some changed paths are not board files, such as event-record or heddle files. `DeleteFunc` drops them, so they stay uncommitted for their own writers. Correct.
  - `UncommittedFiles` fails, for example because the board directory is not a git repository. The error is logged, the write still succeeds, and the lock is still held through the event append. This matches the doc comment. Correct.
  - `CommitPathsHeld` fails. The error is logged, the write succeeds and the files stay for the next write, sync or pull. This is documented and matches how a failed render is handled. Correct.
  - `skipGit` is set: no commit is made. `skipPush` is set: the commit is made and nothing is pushed, which keeps the skip-variable contract. Correct.
- **Render failure** in `boardCriticalSectionRollingBack`:
  - A write that is not `rerenderOnly`: the warning is logged, then `commitBoardFiles` commits `board.json` and whatever renders reached disk. Previously `commitDirty` in the pusher swept the same files under the same lock, so nothing new. Correct.
  - A `rerenderOnly` write, or an `afterSave` failure: the function returns before the commit, and anything on disk stays uncommitted. The pull's leftover step covers that. Consistent.
- **`Bolt.UncommittedFiles`** (`internal/fabricengine/bolt.go`): `WorktreeChangedFiles` includes untracked files, because their worktree status is not `Unmodified` (`internal/gitrepo/worktree.go:31`). The result is sorted, and an error is wrapped. Correct.
- **`claimedUncommitted`**:
  - No changes: returns nil, nil.
  - A read error: wrapped and stored in `LeftoverErr`.
  - Paths no registered replayer claims: excluded. Correct.
- **`BoltPullRule` leftover branch** (`internal/fabriccore/boltpull.go`):
  - `LeftoverRead` is false: asks for `FieldBoltLeftover` under the lock.
  - `LeftoverErr` is set: ends, and the verdict returns the error.
  - `Leftover` is non-empty and nothing has run yet: answers one `StoreBolt` commit.
  - The commit is done: goes on to the sides.
  - The commit failed: ends, and the verdict returns `committed.Err`.
  - All correct.
  - The commit is done but nothing was staged (`Committed` false): the pull goes on, and later steps refuse any change that remains. Correct.
  - `FetchErr` is set, or there is no upstream: the branch is never reached and nothing is committed. The fetch-failed skip is unchanged. Correct.
  - Nothing is behind: the leftover is committed, `Behind` is empty, and the pull ends cleanly with no skip. The commit stays local for the push. Correct.
  - The board was only behind before the commit: the early judgment had `Ahead == 0` and returned empty verdicts with `Tip` empty. After the commit, `Ahead` holds the leftover commit. If that commit changes a run's ledger entry, the run is unjudged and `startsAgain` restarts the pull. Attempt 2 judges early with the commit already in place and converges. This costs one extra attempt but is not wrong. Correct.
- **`BoltPullVerdict`**:
  - The new `LeftoverErr` in the error loop is ordered after the fetch-error branch. A leftover is only read with no fetch error, so the order cannot misreport.
  - The commit-failure check comes before the fast-forward and replay checks, which is the order the flow ends in. Correct.
- **`runCommit` `StoreBolt` case** (`internal/fabricengine/runners.go`):
  - `runPull` builds `env` with `newRunEnv(nil, nil, rec, reader)`. This case does not use `env.fabric`, so it runs safely there.
  - `rec` may be nil, but `Mutations.Append` handles nil (`internal/fabricengine/mutation.go:72`).
  - An error is wrapped with the paths and the checkout path.
  - `KindCommitCreated` is recorded only when a commit lands. Correct.
- **`PullThenCommitWritten` and `Pull`**: a failed leftover commit reaches `runPull` as `outcome.Err`. `runPull` releases the write lock and returns the error, and `writePushed` returns it. Nothing is left locked. Correct.

**Findings**

None.

**Tool calls**

1. Read `gitrepo.WorktreeChangedFiles`, the rest of `judgeWrittenPaths` and `fabriccore.JudgeBoltWrittenPaths`. My context did not show whether untracked files and deletions reach the commit's stage list.

I created no throwaway repositories.
