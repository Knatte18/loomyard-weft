```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F3, F4, F9, F10, F11, F12), looking for cases where the proposed change is wrong or breaks something.

**F-A (MEDIUM): the host wait is read before the pause hold and not re-read after it.**
- Changed text: `runCoreWithin` in `internal/gitexec/gitexec.go`. It now runs `awaitHost`, then `pauserecord.Network`, then `runRemote`. This is the order the F3 fix proposed.
- Case: a call reads "no wait" at T0. A pause then holds it for an hour. Meanwhile another process fails against the host and starts a 30-minute wait, and the wait is still standing when the pause lifts.
- Result: the call goes straight to `runRemote` with no wait.
  - This breaks the requirement that every git network call to the host waits out the standing wait.
  - Under the old order the wait was read last, so this case was covered.
- The same gap affects F9. `started` is the pre-pause read time. A failure noted during the hold gets a `Since` after `started`, so this call's later failure is read as already counted and does not double the wait.
- Evidence: `gitexec.go` reads `awaitHost` at the top and `pauserecord.Network` (which can sleep) after it. `hostwait.Gate.Wait` is never called again.
- Suggested fix: re-check the host wait after the pause hold, or wait on the host after the hold and before the in-flight mark. The latter conflicts with F3, so re-checking is the likely route.

**F-B (LOW): `installHostWaitLimit` may cap daemons that inherit the strand environment.**
- Changed text: `installHostWaitLimit` in `cmd/lym/main.go`.
- The limit is skipped only for an empty strand, a command annotated `AudienceInternal`, or a detached child. The code shows `pusher` and `beam dobby` carry the internal annotation.
- Not verified: whether every other daemon an agent session spawns carries that annotation or a detached flag. Examples are the hub creel daemon (`creelcli.StartHubDaemon`), the Slack relay and the reed watchdog.
- Such a process inherits `StrandNameEnv` from its spawner, so it would get the agent keep-warm cap. Its git calls would then be refused during a long host wait instead of waiting it out.
- This only matters if one of them makes remote git calls.

**F-C (LOW): F11's `errors.Join` makes callers report a started pusher as not started.**
- Changed text: `StartMilestone` in `internal/runpusher/start.go`.
- When the mark fails but `s.start` spawns the pusher, it returns `(true, join(markErr, nil))`.
- The `StartPush` closure in `internal/loomcli/wiring.go` treats any non-nil error as a failed start. It logs "the pusher did not start" and returns `false`, though the pusher did start. `battencli/commitstatus.go` probably does the same.
- Suggested fix: log the mark failure inside `StartMilestone` and return only the start's error, or have the callers distinguish the two errors.

**F-D (LOW): the refusal error reads as a deadline kill.**
- Changed text: the `&GitError{... Timeout: outlasts.Remaining}` in `runCoreWithin`.
- `GitError.Error()` renders any non-zero `Timeout` as "timed out after <wait remaining>".
- The message says a timeout occurred when no git ran. The appended stderr text clarifies it, so this is cosmetic.

**F-E (LOW): F2 can mark the milestone twice for a records pair that holds a landing.**
- Changed text: the `awaitDue` push-now branch in `internal/runpusher/run.go`.
- `runpusher.MarkMilestone` already marks a milestone and sets `PushNow`, and a pair holding a `Landings` entry matches the new `len(entry.Landings) > 0` clause.
- `awaitDue` then marks again at a later `now`. A records target that became owed between the two marks has `FirstOwed` at or before the second mark and pushes in that round.
- This is only a harmless extra push; no data is lost. The review expected the second mark to be a no-op.

I found nothing wrong with F4, F10 or F12. The F10 fix is safe against `fetch -u`, which is `--update-head-ok` and takes no value.

Tool calls: none. My context already held every changed file.

Throwaway repositories created: none.
