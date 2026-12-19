```yaml
lens: guard-reach
outcome: reported
```

I traced each guard, refusal and branch the cards add or move along its entry point, with the guard-reach lens.

**Per guard, reachable or not**
- Card 1, `nextChaseMove`'s hold move for a piecer already in flight: the signature has no input that reaches it, and the guard is left unplaced (finding 3).
- Card 1, `stallSkipped`: reachable, held.
- Card 2, `stopStalls`'s `ok=false` before the call: reachable, but its reach widens (finding 2).
- Card 2, `runStalls`'s `DriverAlive` read failure: reachable, but its reach widens (finding 2).
- Card 2, `overrunBoundOf` fallback when the median is missing, thin or the row held: reachable, held.
- Card 3, `firstPassFacts`' "previous exit was the same": no code state behind it (finding 6).
- Card 3, `admissionOf`'s `failed`: reachable, held.
- Card 6, `lockWait`'s zero branches: reachable, and production takes the `lock.ProbeGrace` branch; held.
- Card 9, `releaseLoopLockAfterHold`: the hold-versus-fresh-wait guard is removed and its state can still occur (finding 1).
- Card 11, `fetchRunForCatchUp`'s nil short cut and the four `fetchFailure` kinds: reachable, held.
- Card 11, `catchUpRefusalOf`'s three kinds: reachable, held.
- Card 12, `countsInHubSlots` with `ErrInvalidAnchor` ahead of the rule: reachable, held.
- Card 12, `childDrives`' lazy facts: reachable, held.
- Card 13, `windowReopens`' `statusFound`: unreachable (finding 5).
- Card 13, `windowReopens`' `closed` and `switchOn`: their read errors widen (finding 4).
- Card 13, `continuePassReason`: a status decode failure becomes a refusal reason (finding 4).
- Card 13, `actRefusalKindOf`, `preDriveStopOf` and `preStepKindOf`: reachable, held.
- Card 14, the wiring case "a teardown whose task worktree is gone": reachable through `battenPreRun`'s found branch; held.
- Card 18, `resumeFailureEnd` (cancel checked first in the method) and `doneActionOf`'s restart of an unparseable marker: reachable, held.
- Card 18, `binaryRestepAction`'s landing-halt skip through `HandBack`: reachable, held.
- Card 19, `createVerdict`'s cancel: reachable, since `cancelErr` runs ahead of the error classification (`create.go:309`, `:331`); held.
- Card 19, `teardownVerdict`: reachable, held.

**Findings**

1. MEDIUM, consistency, `_lym/plan/09-dobby-loop-daily-flows.md` (`releaseLoopLockAfterHold`). Card 9 drops the old helper's runtime check that the hold outlasts the start's lock wait, and adds no check in its place.
   - The new hold is 100 ms, below `lock.ProbeGrace` = 250 ms (`internal/lock/lock.go:16`).
   - So a step that leaves `FreshLockWait` at zero, with its record misread as a fresh start, waits out the release and takes the lock.
   - Step 5 would then still pass: a fresh start also owes a full pass and writes the ticks.
   - The old guard sat in the helper because the sleep scan resolves only literal durations (`loop_test.go:728-731`).
   - Fix: `releaseLoopLockAfterHold` fails the test unless `h.deps.FreshLockWait` is set and below `loopLockHold`.
2. MEDIUM, consistency, `_lym/plan/02-dobby-stall-rules.md`. Two refusals become reachable from states that cannot reach them today, because the card reads facts before the rule's call.
   - `stopStallFacts` carries "whether a settle is live". Today `settlingLive` runs only when the attempt is orphaned or the stop unstamped (`stopstall.go:102-109`), and it can fail (`stopstall.go:140-160`). Read first, a failed read returns `ok=false` for a stop that today returns `nil, true`.
   - `runStallFacts` maps `DriverAlive` "before the call". Today it is read only for a running child with a nonzero `RespawnCap` (`knockoff.go` `readRunStall`, the `child.State != childStateRunning || child.RespawnCap == 0` return). Read first, its error refuses in new states.
   - Fix: the card states that each read happens only where the method reads it today.
3. MEDIUM, consistency, `_lym/plan/01-dobby-chase-rules.md` (`nextChaseMove`). `chaseStall` holds a chased stall while `d.piecerInFlight(slug, stall.Key)` (`knockoff.go` `chaseStall`, after the `ChasedAt.IsZero()` branch). No input of `nextChaseMove` reaches that hold, and the card does not say the method keeps the check before the call. Fix: name the check as staying in the method ahead of the call, or add the input.
4. MEDIUM, consistency, `_lym/plan/13-batten-arm-rules.md`.
   - `continuePassReason`: card 13 maps "the read errors" to booleans. But a status decode failure today returns a plain error, not a `continueRefusal` (`arm.go:279-282`). Mapped into the rule, the continue-pass refusal becomes reachable from a decode failure.
   - `windowReopens`: `windowClosed` and `battenSwitch` errors are returned today, and only after an unattached client (`window.go:400-409`). As boolean facts read before the rule, their errors become reachable when a client is attached, or they are swallowed.
   - Fix: the decode failure and the two read errors stay in their methods, at today's points.
5. LOW, consistency, `_lym/plan/13-batten-arm-rules.md` (`windowReopens`' `statusFound`). The only caller of `reopenWindow` is `battenPreRun`'s found-status branch (`arm.go:767-784`), so no state reaches `statusFound` false. The "fresh start with no status" row is `battenPreRun`'s found=false branch, shown by `FreshStart` in `reopen_window_test.go:143`, not a `windowReopens` case. Fix: drop the input and that row.
6. LOW, consistency, `_lym/plan/03-dobby-start-rules.md` (`firstPassFacts`). The fact "whether the previous exit was the same" matches no branch of `firstPassExited` (`starts.go:752-809`). The catch-up's answer comes from `oweCatchUpForStart`'s `originStops` fingerprint and success count (`starts.go:811-829`). Fix: replace the fact with what the code reads.

Tool calls:
- Grepped the value of `lock.ProbeGrace` and the callers of `reopenWindow`, and outlined `reopen_window_test.go`'s rows. The manifest had neither the constant's value nor the callers.
- Read `arm.go:765-790` and `reopen_window_test.go:98-146` to see the state `reopenWindow` is reached in and the fresh-start row. Neither was in the manifest.

I created no throwaway repository.
