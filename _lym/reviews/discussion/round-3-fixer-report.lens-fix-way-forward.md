```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that the refusals, next steps, rows and tests this fix introduced can be reached from the state they name and lead to progress (fix-way-forward lens).

Findings:

1. **MEDIUM.** D9's replay-loss bullet. The changed text is "`syncBoard` and `pushOwnerCommit` append before they return a failed push's error as well as after a clean push", followed by the sentence it kept: "The board pusher's step then reports progress, so its next pass pushes those lines."
   - **Summary:** On the new failed-push path, the step that would push the event lines can never run.
   - **Evidence:** `syncBoard`'s step returns `false, fmt.Errorf("sync push: %w", err)` when `bolt.Push` fails (`internal/boardengine/sync.go:58-59`). A step that returns an error reports no progress, so `bolt.Sync` makes no next pass.
   - **What reaches origin, and when:** the appended lines are committed locally. They go out only at the next push some later board write or pusher start makes. The `pushOwnerCommit` path has no pusher step at all (`internal/boardengine/ownerset.go:195-197` returns the error straight to the verb).
   - **What the text needs:** the bullet should say where a failed push's event lines get pushed. For example, the append starts the Bolt pusher, as D8's appends do, and that pusher's next run pushes them. The progress sentence should then be limited to the clean-push path.

2. **LOW** (more a consistency point than a way forward). D9's rewritten closing sentence: "The pulls and pushes outside these four … only log their losses."
   - **Summary:** Narrowing from "outside `boardengine` and `beamcli`" to "outside these four" leaves part of the bullet's own opening uncovered.
   - **Evidence:** `SetOwners`' pull through `PullThenCommitWritten` (`internal/boardengine/ownerset.go:177`) is a `boardengine` pull that replays local commits, and the bullet opens with "in a pull or push `boardengine` runs". That pull now only logs its losses, unless the carrier is the `Mutations` record that `pushOwnerCommit` also receives (`rec`, line 195), in which case `pushOwnerCommit`'s append would cover it. The text doesn't say which.

No other ways forward fail. The new acceptance row can be reached in a tier0 dobby test: the clock (`Deps.Now`) and the probe interval (`Deps.ProbeInterval`) are injectable, so a test can write a state record with a recorded tick at `full`, then run a tick much later that reads `true`. A held note's way forward, the operator promoting it by hand, is unchanged and still reachable.

I created no throwaway repository.

Tool calls:
- grep of `internal/boardengine/sync.go` and `ownerset.go` for the lock and push sites. My context did not show whether the new appends' fresh lock could wait on a lock their own caller holds.
- Read `internal/boardengine/sync.go:35-94`. My context lacked `syncBoard`'s step, which decides whether "reports progress" can happen after a failed push.
- Read `internal/boardengine/ownerset.go:370-429`. My context lacked `pushOwnerCommit`'s retry loop and how it returns.
- grep of `ownerset.go` for `pushOwnerCommit`'s caller. My context lacked whether that caller holds the board write lock while it pushes.
- Read `internal/boardengine/ownerset.go:150-204`. My context lacked the caller's pull, which releases its locks before the push.
