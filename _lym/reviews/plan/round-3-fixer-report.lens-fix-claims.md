```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD.

1. **MEDIUM**: card 8, the records-side check, "and the push lock (`gitrepo.PushLockFileName`)". The pair push does not take that lock, and the files it does lock are not checked.
   - `PushPairAnchored` locks `weftPushLockFile` and the write lock under `fabriclayout.RecordsLockDirPath(weftPath)`, a directory inside the records worktree (`internal/fabricengine/pushanchored.go:156`, `:255`; `recordsgit.go:155-159`; `hubpaths.go:226`). It also keeps holder and flag files there (`holdPushLock`, `coalesceFlagged`).
   - `PushLockPath()`, the git-dir lock, is taken by `retryBoltPush` (`pushclassified.go:1039`), not by this push.
   - As written, card 12's "before it takes any lock it returns `refuseLinkedRecordsGitFiles`' refusal" leaves the push's own lock files in the tent-writable records worktree unchecked. The lock acquire there opens through a link.
   - Fix direction: add the records lock dir to the refused rels (the function takes a second root), or name those files in card 12's bound.

2. **MEDIUM**: card 12's bound, "the files the push keeps of its own, such as its failed-push record, are written as outside a host run and follow a link". The example is wrong.
   - The failed-push record lies under `HubScratchDir(hub)`, which is `BoltDir(hub)/.lym`, not under the records worktree or its git dir (`failedpush.go`, `hubpaths.go:98`). I did not check whether a tent can write there.
   - It is written through `state.UpdateJSON`, then `fsx.AtomicWriteBytes`, a temp file and rename (`state.go`), which does not write through a planted final link.
   - The files that do follow a link are the lock files in the records lock dir (finding 1), which the old bound covered with the word "lock" and the new text drops.

3. **LOW**: card 12, "`RemoteOnlyCommits` keeps its origin check ahead of its HEAD reads and delegates". The card does not say `remoteOnlyCommitsOf` keeps its own no-origin answer for the host caller. The body being moved takes `hasOrigin` from `RemoteURL` and returns empty without it (`internal/fabricengine/remoteonly.go`). If the check stays only in `RemoteOnlyCommits`, a host reset in a hub with no origin runs `ls-remote` and refuses.

The other added claims I checked hold against the code in context: the `dotgit.Read` and geometry preset, the lock self-deadlock, `moveOwnRef` covering the own-ref moves, and the 1.3 s tier0 sum (card 7's new lock subtest adds a negligible amount).

Tool calls (4 of 6; no throwaway repositories):
- grep for push-lock, failed-push and exclude writers: context did not show them.
- read `failedpush.go`, `pushclassified.go` and `pushanchored.go` spans, and grepped `state` writers: record location and write method were not in context.
- read `state.go`, `pushanchored.go`, `recordsgit.go` and `HubScratchDir`: atomic write and records lock dir were not in context.
- grep for the locks the pair push takes and `RecordsLockDirPath`: needed to confirm which lock files `PushPairAnchored` opens.
