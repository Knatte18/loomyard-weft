```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the Goal's points (lens: code-scope).

**Changes to decisions** (the record has no `Added after Discussion` entries)

| Change | Traces to |
|---|---|
| `chaseline.go`: batten halt text, verbs, `decisionTail`, `postWay` | Cause 3, all bullets |
| Renderers moved out of `knockoff.go` | forced by the file-length limit |
| `pauserecord.Entry.LymReason`, `Coverage.LymReason`, `PauseRequest.LymReason`, `PausePair` reason, `pushCheckPauseReason` | Cause 2, bullet 1; coverage also bullet 3 |
| `pausestall.go`, pause kind, `knockOffRun` pause branch | Cause 2, bullets 2 and 3 |
| `runNotices` admits halted batten states; `noteHalt` and `nudgeTakesIdle` guards | Cause 2, bullet 4, and forced by it |
| `chaseAgain`, `Chases`, `LastChasedAt`, repeat tail | Cause 4, bullet 1 |
| `postDue`, `slowKind` guard dropped, idle and overrun post wording, `stopclass` row text | Cause 4, bullet 2 |
| `chasewait.go` in both packages, `ChaseWaits`, `cli.go` | Cause 4, bullet 3 |
| `role-chases.md`, `docs/overview.md`, package docs, study preamble and index, tests | forced by the above |
| "The desktop launcher" section removed from `dobbyengine/doc.go` | none |

**Decisions to changes**

| Decision | Built |
|---|---|
| C3.1 batten run and its verbs in the chase | yes |
| C3.2 decision tail fits the stop | yes |
| C3.3 knock-off post says the same | yes |
| C2.1 a pause lym sets carries its reason | partly, finding 1 |
| C2.2 such a pause is chased past the idle bound | yes: it opens at the quiet window and is chased `halt_chase_min` later. The study states the idle bound as 30 idle minutes and 10 more |
| C2.3 a chosen hold stays quiet | yes |
| C2.4 notices read the child when batten is not running | partly, finding 3 |
| C4.1 a standing stall is chased again each interval | partly, finding 2 |
| C4.2 knock-off after the second chase, slow stalls included | yes |
| C4.3 the orch's wait | yes |

**Findings**

1. **BLOCKING, scope, `internal/hibernateengine/wake.go:114`**: a second pause lym sets on its own still carries no reason.
   - After a hibernate wake's origin reconcile, `holdRuns` pauses each stopped run with `PauseRequest{Slug, Grace}` alone, and the entry outlives the request.
   - No one chose that pause. It stops a run because origin moved, as the push check does, and it still holds every stall and notice without end.
   - `run.WayForward` is at hand as the reason. The Goal's bullet covers any "pause lym sets itself", not only the push check's.
   - Evidence: `internal/hibernateengine/wake.go:97-119`, `internal/pauserecord/record.go:263`.

2. **BLOCKING, scope, `internal/dobbyengine/knockoff.go:471` (`liftStall`)**: a stall chased before a pause is never chased or posted again after the pause lifts, even if it still stands.
   - `liftStall` clears `HeldAt` only for an unchased stall, and `chaseStall` returns on a held one.
   - This is the told-once hole of cause 4, and the Goal makes no exception for a lifted pause.
   - The diff's reason, "the pause answers its chase", cannot hold for a pause lym set, which no one chose. Yet `holdKnockOffs` holds the stalls under that pause too.
   - Evidence: `knockoff.go:376`, `468-476`, `628`; kept on purpose in `doc.go` ("it is chased and posted no more") and in `summary.md`.

3. **MEDIUM, scope, `internal/dobbyengine/runnotice.go:216`**: the notices admit only blocked, failed and awaiting batten states.
   - The Goal says to read the child of a run "whose batten status is not running". A paused batten run's child still goes unread, and the new row `ARunWhoseBattenStateIsPausedSendsNothing` pins that.
   - `summary.md` describes the narrower reading but does not call it a departure.
   - Either admit the state or have the narrowing ruled on.

4. **LOW, scope, `internal/dobbyengine/doc.go` (commit `a63ba6b27`)**: the removed desktop-launcher section traces to no decision.
   - It documents live behaviour this task does not touch. It was cut only to make room under the length cap for the new text.
   - Most of it survives in `launcher.go:1-3` and the comments on `addLauncher` and `removeLauncherIfOwnsNothing`, so little is lost.
   - The fix is to restore it and shorten the stall-chase section this diff grew. `summary.md` does not mention the removal.

Outside my lens: `internal/dobbyengine/template.yaml`'s `halt_chase_min` comment still says "chases the orch once" and "never posted".

**Tool calls**
- `launcher.go`, the base length of `doc.go`, and the launcher's callers: my context held only grep hits, and I needed to know whether the removed text survives.
- `hibernateengine/wake.go:1-85` and the caller of `holdRuns`: my context held only the function, not who decides the pause.
- `battenshed/innerrun_pause.go` and the uses of the paused state: to see what puts a batten run in `paused`, for finding 3.

No throwaway repository was created.
