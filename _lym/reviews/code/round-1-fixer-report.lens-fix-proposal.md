```yaml
lens: fix-proposal
outcome: reported
```

Checked the fixes made as the review proposed, looking for cases where the proposal itself is wrong or breaks something.

**MEDIUM: the `Pull` seam comment in `internal/actionengine/runner.go` claims more than the F2 fix does**
- The comment says `Pull` "must give up with an error when ctx ends or a pause stands, never wait either out".
- The carried gate is read only when a network call enters it. A pause that arrives during a running fetch does not end that fetch.
- With a standing host wait on origin, the call sleeps in `awaitHost`, which ends on the context but not on a pause. A paused probe only answers false, so the runner holds all the locks until the host wait ends or the 10-minute bound passes.
- D4 asks that a pause free the locks at once. Either narrow the comment to "starts no network call under a pause", or end `pullCtx` when a pause appears.

**LOW: a pause lifted right after it fails a call settles the action as failed (`runner.go#pull`, proposal step 3)**
- The gate's `Sleep` error fails the fetch. If the pause lifts or expires before the second `PauseRequested` read, `paused` is false.
- The run then ends as "the pull of the prime was refused: ... held by a pause", and the operator has to release the action again.
- The window is small. Matching a sentinel error from `Sleep` with `errors.Is` would close it, if the pull keeps the `%w` chain (I did not check that it does).

**Note for the fixer-report, not a defect in the change: F5's premise is narrower than the review states**
- `launchRunner` starts the runner as a child of the dobby, and `liveUnsparedChild` counts any child that is not a push or sync. `PassInFlight` therefore already waited for such a runner.
- The new wait matters only for a runner orphaned by a dobby that ended or restarted as a new process. The change is still sound.

Nothing else to report on F1, F3, F4 or F6 to F10. `BeginAnchorChange` writes the move record before the wait, so the dobby starts no new action while the anchor move waits.

Tool calls:
- One `grep` for `BeginAnchorChange`, `ActionRunsDir` and `MoveRecords`: my context did not show when the move record is written or where the run records live, which F5 and F9 depend on.

No throwaway repositories created.
