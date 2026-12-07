```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the Goal points and the added entry, and each of those to the changes that build them.

**Per decision**
- G1, keep pushing a paused run's commits (or refuse commits in a paused worktree). Built by C1 and C2. It takes the "keep pushing" branch.
- G2, the dobby posts a notice to the orch once the sync field passes a threshold, naming each owing target, since when and why. Built by C3 and C5. The trigger and delivery path (`PushSummaryDeps.Threshold` = `PushTiming.NoticeAfter`, `d.deps.Notice` → `handDobbyLine` KindNotice) existed already and the diff leaves it alone. The diff adds "since when" and "why", and corrects the closing sentence.
- G3, a pusher that declines to push says why in its output and its log. Built by C3 and C4, with two silent exits left (finding 1).
- A1, Added after Discussion: the alarm reaches the orch for a diverged-branch pause, and a writer is stopped from amending a pushed commit. The alarm half is built by C2 (the check runs under a pause, and a stop is recorded as a check stop) and C5 (the owed line carries the check stop's reason). The amend half is built by C6.

**Per change**
- C1 — `runpusher` `readPause`/`pauseState`, `PauseHolds`, and `start`'s `pairHeld` holding only on a hub pause, a Bolt hold, or a check stop under a run pause. Traces to G1.
- C2 — `loomcli/prepush.go` `newPusherPrePushCheck`/`prePushCheckOf`, the pause seam that skips an already-covered run, and the wiring in `pusher.go`. Traces to G1, since it keeps the divergence stop once pushes go on under a pause, and to A1.
- C3 — `pushledger.Entry` gains `Declined`, `CheckStop` and `LastFailure`. In `runpusher`: `recordDeclined`, `noteDeclined`, `declineStart`, `markOwed`/`recordAttempt`/`settleLevelEntry` clearing these fields, and the reason constants. Traces to G2 and G3.
- C4 — `runpusher.Run` returns `declined` and logs it, and `lym loom pusher` prints a `declined` field. Traces to G3.
- C5 — `dobbyengine/pushsummary.go`: the owed-since time, the why, and the closing sentence that depends on whether every branch is retried. Traces to G2 and A1.
- C6 — the `shellguard` `amend` row (`amend.go`), its tests, and the `claudeengine` settings test and golden. Traces to A1.
- C7 — heredoc patterns moved from `rows.go` to `heredoc.go`, and the ratchet in `filelength_test.go` lowered to 1003. Forced by C6 (the PATTERN-file-length ratchet). The commit message says so.
- C8 — `pattern/PATTERN-owner-machine.md` background edit. Forced by C1: the old rule text, that a pause covering the run stops the push, went stale.
- C9 — the doc comments in `runpusher/doc.go`, `loomcli/doc.go` and `dobbyengine/doc.go`, and the `pusher` Long help. Forced by C1–C5.
- C10 — commit 8df7dc4aa (Bash deny counts in Prepare's gate cases), the `parentpush_integration_test.go` call-site updates, and the `newdeps`, `pusher_test` and `seams` test renames. Forced by C6 and by the signature changes in C1 and C4.

No change lacks a decision, and every decision has at least one change building it.

**Findings**

1. LOW · class `design` · `internal/runpusher/run.go` `Run` — G3 is only partly built. Two exits from the pusher loop leave a push unpushed without a reason in the output or the log:
   - After a pass reaches level, `workRemains` can turn up a reason (refused push, hand-over mark, gone worktree) for a commit that arrived in the meantime. `Run` then returns `"", err` with nothing logged or printed.
   - On the loop's re-take of the lock, `if !acquired { return "", nil }` exits silently, unlike the first take, which logs and returns `reasonLockHeld`.

   Evidence: the run.go hunk of diff piece 005, around new lines 257–269: `more, err := workRemains(deps); if err != nil || !more { return "", err }` and `if !acquired { return "", nil }`.

Tool calls: none. No throwaway repositories created.
