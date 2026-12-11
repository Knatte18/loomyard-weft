Task: check that each claim the fix added or rewrote holds against the code at this worktree's HEAD (fix-claims lens).

**1. MEDIUM.** The claim about resume is wrong for go-seeded runs.
- **Changed text:** D1 landing bullet, "`lym loom resume` is not the way forward: it wakes a parked driver agent, whose step runs in its tent and refuses again."
- **Summary:** This holds only for a run whose driver agent is live and parked. A go-seeded run that has no live driver is handled differently, so the sentence states a behaviour the code does not have.
- **Evidence:** In `internal/loomcli/resume.go:149-168`, when `!driverLive` and the seed's driver is `shedrun.DriverGo`, resume does not wake anything. It calls `c.spawnGoDriver()`, which is `spawnDetachedDrive` from the caller's own executable (`internal/loomcli/cli.go:242`). Run from a host shell, that Go driver starts outside every tent, so its step would rerun Finalize and land.
- **Suggested fix:** Narrow the sentence to a run with a live parked driver, or say why resume is avoided as a general rule.

**Claims checked and found to hold:**
- **`landingHalt` gives a blocked halt.** `landingHalt` → `halt` sets `out.Halt` (`internal/landingshed/stuck.go:55-69`), and a Halt verdict persists `StateBlocked` (`internal/shedengine/run.go:426-447`).
- **`Shed.Step` releases the run lock as it returns.** It calls `lock.TryAcquireWriteLock` followed by `defer runLock.Release()` (`internal/shedengine/run.go:598-605`).
- **The run lock is the one Shed takes around each Run and Step.** `Spec.LockPath` says so in its doc (`internal/shedverbs/spec.go:157`).
- **A step does not short-circuit a blocked run.** The `stepLocked` comment states it (`internal/shedengine/run.go:232-234`).
- **A host-shell `--until-stop` loop reruns Finalize.** Its first child runs without checking the state (`internal/shedverbs/loop.go:416-428`).
- **A parked driver holds no run lock.** Consistent with `resume.go:135-140`, which treats a held run lock on a halted run as post-run work still finishing.
- **`revivalLine` passes no guarded path and has no runner.** It calls `checkStart(confinement, paneDir, nil, ...)` (`internal/shuttleengine/tenter.go:184`).
- **A check start today reports only writable paths.** `Check` has only `NotEnforced` and `Writable` (`internal/tenting/tenting.go:231-238`).
- **The carve-out quote is exact.** It matches the PATTERN line word for word (`decision-record.md`, PATTERN changes).

No throwaway repositories created.

Tool calls:
- Grepped `halt`/`landingHalt` in `internal/landingshed/stuck.go` and the Halt handling in `run.go`. My context showed only `landingHalt`'s signature, not what `halt` sets.
- Grepped the loop and drive files for loop and driver-lock refusals. My context lacked whether a second stepper is refused.
- Read `internal/loomcli/drivewiring.go:55-89`. My context lacked how the Go driver behaves at a stop.
