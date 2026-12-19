```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fix carried out as written (F2–F8).

**1. BLOCKING: F2's "count those refusals toward `resumeRestepAttemptCap` as now", in `resumeRestep`** (`internal/battenshed/innerrun_resumestop.go`)

A driver that is still working now spends the whole cap, and the run then stays halted for good, even after that driver parks.

Concrete case, the one the change targets:

1. An llm driver's step reports the dead loop, and the child reads `failed`.
2. The driver is still live with no park marker. It forks to read the stop, may run the arbiter (a cold agent on a stronger model), then parks (`contracts/stencils/shed/shed-template-driver.md`, "Error and interrupted stops" and "Parking").
3. Batten now spawns over the live strand. It runs `lym loom start --no-wait` (`internal/battencli/wire.go:491-497`), so there is no park wait.
4. A live unmarked strand over a `failed` run is refused at once with `StartNotParkedKind` (`internal/loomcli/start.go:436-458`).
5. The notice probe defaults to 30s (`internal/beamcli/dobbydeps.go:70`). With the doubling wait, the five attempts fall at 0s, 30s, 90s, 210s and 450s.

If the driver parks later than 7.5 minutes, `resumeRestepOwed` is false and `HaltQuiet` reads quiet. Parking writes a marker, not the status file, so the `written` time does not move and no new watch starts. The parked driver that `lym loom start` could now resume is never resumed.

A draft left in the parked driver's pane (`StartDriverBusyKind`) exhausts the cap the same way.

Before the fix a live strand spent no attempt. The proposal removed that wait without keeping not-parked and busy refusals from being terminal. `ARefusedSpawnIsRetriedUpToTheCap` pins this behaviour, using `ErrChildNotParked`.

A sound change would not count `ErrChildNotParked` or `ErrChildDriverBusy` toward the cap. The backoff up to `binaryRestepCeiling` already limits the passes. The summary and doc comment would need to say the same, and the cap test would need a different refusal.

**F3 to F8:** no findings.

Tool calls (3 of 6), all reads; no throwaway repository was created:
- grep of `wire.go`, `parkwait.go` and `start.go`, for how batten's spawn and start's park wait are wired, which my context lacked.
- grep for `childStartArgs` and the notice probe, for whether `--no-wait` is passed and the probe's length, which my context lacked.
- The same call's `start.go` waiter grep, to confirm `--no-wait` refuses at once, which my context lacked.
