```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals F1, F2 and F4, which were fixed as proposed. F3 was fixed differently, so I skipped it.

**MEDIUM — `HeadContains` (`internal/fabricengine/warpforward.go`)**
- Summary: F2's proposal makes each `HeadContains` call do more than one ref read, which breaks the doc comment's bound.
- The comment on `HeadContains` says "a caller that polls an unchanged worktree reads one ref".
- The fix builds a fresh `newSnapshotReader("", nil)` on every call and reads HEAD through `reader.headCommit(worktreePath)`.
- `headCommit` first calls `filesRefStorage(dir)`. That calls `dotgit.ListWorktrees(dir)` (`internal/dotgit/worktrees.go:50-80`).
- `ListWorktrees` finds the common dir, reads the repository config, then reads the main worktree and every linked worktree.
- The reader's `fileRefs` cache lives in the reader, so a new reader per call never reuses it.
- The case that breaks it: a poller on an unchanged worktree in a hub with N pairs now does that work on every poll. Before, it read one HEAD through `repo.CurrentSHA()`. The kept-answer cache saves the history walk but not this read.
- The fix is either to reword the comment or to keep the cheap HEAD read for the poll path. The reader's in-process read is not cheaper here, and the proposal makes this path slower.

**No other findings**
- F1: `reader.repo(path).UpstreamSHA()` is the same handle and call as the old `s.repo.UpstreamSHA()`. The `ErrNoUpstream` / error / default switch is the old one, and `errors` and `gitrepo` were already imported. `reader.upstream` has many other callers (`pull.go`, `merge.go`, `handover.go`, `hubpull.go`, `anchorchange.go`, `mergeguards.go`), so it is not left dead.
- F2, `parentHoldsTaskWorkAt`: `fabric.go:58` shows `Open` sets `code` to `gitrepo.New(warpPath)`. Reading `pairLocation.WorktreePath()` therefore reads the same checkout, which assumes `warpPath` equals `WorktreePath()` (not read). The `refTip` empty-string result matches the old `ErrRefNotFound` → false. The `reader` is built once per call, so its cache holds. The proposal never used `tip` beyond the empty check, which is fine.
- F4: the summary text is the proposed replacement, and `lym loom validate-description` passed.

Tool calls: 1. A single Bash call ran `grep` for `ListWorktrees` and the `code:` assignment in `fabric.go`, plus a search for callers of `reader.upstream`. My context lacked `dotgit.ListWorktrees`'s body, the `Open` construction and the `reader.upstream` callers.

No throwaway repositories created.
