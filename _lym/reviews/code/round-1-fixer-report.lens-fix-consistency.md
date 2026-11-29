```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over commit c4ce6e2e6 and the `_lym/landing/summary.md` edits.

1. **MEDIUM**: the new run-lock wait wording in `internal/loomcli/doc.go`, `docs/overview.md`, `_lym/landing/summary.md` and `start`'s Long help.
   - **Claim:** `start` and `resume` both wait for a held run lock (or Go driver lock) over a halted run. doc.go says "A halted run whose run lock or Go driver lock is still held is waited for the same way, until the lock is released."
   - **Code:** `start` does not do that when a live driver strand has its park marker and the lock is still held. `mustSpawn` is false and `parkedLive` is true (`start.go`, `parkedLive := !mustSpawn && driverAction == driverStrandLive && markerStatErr == nil`), so it calls `resumeParkedDriver` at once. The new `else if runLockHeld` branch is never reached.
   - **Twin left as it was:** `resume` checks the run lock and driver lock before it looks at the marker, so it waits. `TestResumeVerb_WaitsForThePark` pins this in "a run lock released during the wait lets the parked driver be woken" (`marker: true, runLock: true`).
   - **Decision record:** "Both verbs wait for the park, or for a run lock on a non-running run to be released."

2. **LOW**: `_lym/landing/summary.md`, sentences that now disagree with the new "`start` gains a run lock refusal" bullet.
   - The intro says both verbs "refused with `driver_not_parked` whenever ... a lock of the driver's post-run work was still held".
   - "The wait" says "Where `start` and `resume` refused with `driver_not_parked`, they now wait", and lists the run lock among those cases.
   - "Its bound" says "the same message as before".
   - "The refusal is the attempt's own" says "the same refusal, at the same site, as before".
   - The new bullet says `start` used to answer success over a held run lock, so none of these holds for that case.

3. **LOW**: `_lym/landing/summary.md`, "Tests". It still says `parkwait_test.go` "holds two tier0 table tests". The fix added a third, `TestStartParkWaiter_FollowsTheNoWaitFlag`.

4. **LOW**: `refuseRestart` in `internal/loomcli/ownercheck.go`. It now runs the pause check too, but the file header still describes only the owner and act-rule judgments and their two refusals.

I made no further tool calls.
