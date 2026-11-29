```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a goal point of the board entry (code-scope lens).

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.
- G1: in `nextPauseEpisode`, skip stops whose state is awaiting.
- G2: count a failed or blocked stop only when batten raised it as a pause refusal.
- G3: batten marks that refusal with a named kind on the run status, never by matching message text. The status carries no such kind today.

**Per change**
- C1, the shed refusal mark: new `internal/shedengine/refusal.go` (`RefusalKind`, `RefusalPause`, `MarkRefusal`, `RefusalOf`), the `Status.Refusal` field in `status.go`, `persistFailed` and the `refusal` parameter on `persistMarked` in `run.go`, and the package doc section in `doc.go`. Traces to G3: it is the named kind on the run status.
- C2, every other write clears the field: `failedstop.go:90`, `goto.go:138`, `goto.go:280`. Forced by C1, so no stale kind outlives the failed write.
- C3, the child's refusal gets a named kind: `shedrun.StartPausedKind` in `paths.go:145-149`, and `refuseRestart` emitting `"kind": "paused"` in `ownercheck.go:111`. Forced by G3. Batten reads its child's refusal only through the envelope, and without a declared kind it could tell the pause refusal only by message text, which G3 forbids. The test changes in `parkwait_test.go`, `pausehold_test.go` and `resume_test.go` follow from this new kind.
- C4, batten marks the failed spawn: the `StartPausedKind` case in `childSpawnError` (`wire.go:550-551`) and its doc lines. Traces to G3: batten raises the refusal marked. The new row in `wire_test.go` comes with it.
- C5, the dobby reads the mark: `RunView.PauseRefusal` in `passes.go` and its read in `dobbyreads.go:248`. Traces to G2.
- C6, the hand-back rule: `handedBackByPause`, the new state constants, both call sites in `nextPauseEpisode`, the `dobbyengine` doc lines (`doc.go:60-62`), and the new rows in `pauselift_test.go`. Traces to G1 and G2.
- C7, commit `2b40781`, which re-breaks the `nextPauseEpisode` comment at sentence boundaries. Forced by C6's comment edit.

**Per decision**
- G1 is built by C6: the `runStateAwaiting` arm returns false, and the `AnAwaitingHandOffWhileCovered` row covers it.
- G2 is built by C5 and C6.
- G3 is built by C1, C4 and C3, with C2 completing C1.

**Findings:** none. Every hunk traces to a goal point or is forced by a traced change, and every goal point has a change that builds it. Shedding the stale kind on goto, relaunch and `WriteFailedStop` (C2) and the new envelope kind `paused` (C3) are both forced by G3, so neither is unrequested scope.

Tool calls: none. My inherited context held the diff, the decision record and the board entry.
