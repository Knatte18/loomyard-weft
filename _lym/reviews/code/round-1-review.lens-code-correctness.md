```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `6556d529..HEAD`.

**Cases run**

`shedworktree.Snapshot`
- On a branch, no marker: `ReadHeadDetached` gives (false, false), so `CurrentBranch` names the branch. Correct.
- On a branch with a stale marker: (false, true), so the real branch is still read and the marker's name is not used. Correct.
- Detached with a marker: branch is `""`, with HEAD and tracked dirty hashes read as before. Correct.
- Detached with a marker that is empty or names another branch: branch is `""`. The marker's content is never used, so nothing wrong is recorded. Correct.
- Detached, no marker: `CurrentBranch` returns the old error and the snapshot is refused. Correct.
- `ReadHeadDetached` fails, for example on an unreadable marker: the error is returned with a zero snapshot. This can now also refuse a worktree that is on a branch, but the error names the marker read. Correct.
- HEAD put back on its branch between the two reads: `CurrentBranch` succeeds. If the marker is removed while HEAD is detached, it errors. Neither yields a wrong snapshot.
- `HeadSHA`, `DirtyPaths` or the hashing fails: handling is unchanged and the error is returned. Correct.

`WorktreeSnapshot.Equal` / `worktreeChangedBy`, with an empty branch at spawn
- Unchanged worktree: equal, so the verdict is acted on. Correct.
- Moved HEAD, checked-out branch or edited tracked file: not equal, so tampered. Correct.
- Marker removed by the tackler while HEAD stays detached: `Snapshot` errors, and `tackle` hands back with "could not run". Correct.

`shedarbiter.readEdits`
- Nil seam or nil snapshot: returns no edits before the new branch is reached. Correct.
- Detached at spawn, nothing changed: passes the new check, and `Changes` and `Dirty` are equal, so there is no problem. Pre-existing dirty paths do not count. Correct.
- Detached at spawn, HEAD moved by a commit or otherwise: the new branch reports a problem naming both SHAs. A resume is handed on, and an agent's own hand-on carries the note through `appendTo`. `commits` stays empty, but the new SHA is in the question. Correct.
- Detached at spawn, HEAD same, new uncommitted path: "left uncommitted changes". Correct.
- Detached at spawn, a branch checked out afterwards: a problem is reported and the resume is handed on, but the message is wrong. See finding 1.
- On a branch at spawn, detached afterwards with no marker: the `Snapshot` error becomes a problem. Correct.
- On a branch at spawn, detached afterwards with a stale marker: `left branch "task" for ""`. The outcome is correct, but the wording has the same fault as finding 1.
- On a branch at spawn, HEAD moved: the new branch is skipped and the ancestry and log reads are unchanged. Correct.

`TestCall_Edits` and `TestArbiterSeam_ReadsChangesAndSnapshot`
- Traced by reading, not run. The `spawnDetached` row reaches the new branch before any ancestry read, and the expected values match the code.

**Findings**

1. **LOW, class `design`**, `internal/shedarbiter/edits.go`, the `current.Branch != spawned.Branch` check
   - **Summary:** an arbiter spawned on a detached HEAD that ends on a branch gets the problem `the arbiter left branch "" for "task"`. No branch was left; HEAD was detached.
   - **Effect:** the text becomes the hand-on's reason and goes into the parent's question, so the parent is told of an unnamed branch rather than a detached HEAD. The reverse case gives `left branch "task" for ""`. The verdict itself is right; only the message is wrong.
   - **Why it is new:** the diff makes an empty `Branch` a legal value, and this message was written for named branches only.
   - **Fix:** word an empty branch as a detached HEAD in this message, in both directions.
   - **Evidence:** the check stands just above the added block in `edits.go`; `Snapshot` in `internal/shedworktree/shedworktree.go` yields the empty branch; `conclude` and `handOnWith` in `internal/shedarbiter/call.go` pass the text on.

No other finding from this lens.

**Tool calls:** none. No throwaway repository created.
