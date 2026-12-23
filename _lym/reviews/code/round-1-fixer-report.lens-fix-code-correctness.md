```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness).

I found no wrong result and no broken caller. I traced these:
- `restorePausedRuns`: the restored, left-alone and failed paths.
- `restorePausedRun`: every error path, and the `dobbydeps.go` wiring.
- `OpenPausedWindow`: booted, attached, detached and a failed `list-clients`.
- `viewerOnPausedWindowLocked`: a failed read reports false.

No new test function was added. The changed restore subtest was red-checked against both breaks, and the changed `cli_test.go` literal against the old message.

Findings, both wording only:

1. **LOW**, `Deps.RestorePaused` comment in `internal/dobbyengine/loop.go`: "reports false for a session it leaves as it is, one with a live agent" names only one of the two cases. A session with an already open paused window also returns false (`pausedWindowNeededLocked`), as the `doc.go` paused-runs bullet and the `RestorePausedWorktree` comment both say.

2. **LOW**, `docs/overview.md`, the added sentence "A restore of a paused run at a hub start runs it again too" and the line near 1146, "When the hub starts, each paused or held run gets its reed session back": both are narrower and broader than the F1 code. The restore also runs after a dobby re-exec, and only for runs paused before that process started (`pausedBeforeStart` in `pausedruns.go`).

Calls made:
- `grep PausedAt` in `pauserecord` and `tenderengine`: my context did not show whether a re-pause moves `PausedSince` past the dobby's start.
- `sed` on `tenderengine/pause.go` and `bolthold.go`: the grep hits did not show whether an existing entry keeps its time or which entries an adopt writes. Nothing there led to a finding.

I created no throwaway repository.
