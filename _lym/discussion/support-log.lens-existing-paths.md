```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already read or write the state D7–D15 change.

**Findings**

1. **BLOCKING, D9 (runner environment).** D9's allowlist drops entries the caller adds to every tier's env itself.
   - D9 builds the farm env from the farm user's `PATH` plus the hub `env` module and the tier's entries, never the session env.
   - Every local tier run also gets entries that come from neither source:
     - `gateslot.WithTestCacheOff` rewrites `GOFLAGS` to add `TestCacheOffFlag` (`internal/gateslot/pool.go`, applied in `runTierCommands`).
     - `gateEnv` calls `withBuildServerOff` and `gateslot.StripPrebuilt` (`internal/gatecli/run.go`).
     - `runMarkerEntry` adds the enclosing-gate marker that nested calls and the process cap read.
   - Without the test-cache-off flag, the farm's shared RAM `GOCACHE` (D10) answers tests from Go's test-result cache. `septim-gate-measure.md` shows that is what its warm runs measured, so farm verdicts and timings diverge from local ones.
   - The record should say the caller sends the env exactly as the gate builds it after these steps, minus session entries; or that the runner reapplies `WithTestCacheOff`, the marker and the build-server-off entry.

2. **MEDIUM, D8 and D14 (stray check and retries sit above the seam).**
   - `untrackedBeforeRun` and `checkStrayFiles` are called from `runTierChecked` (`tierrun.go`) and from `run.go`, above `runInvocations`, where Notes puts the seam.
   - Unchanged, the caller lists its local worktree before and after a farm run. That check is redundant, and it can blame the farm run for stray files that local concurrent work created.
   - The record should say the farm's stray result replaces the caller's check for a farm attempt, while a local rerun keeps the local check.

3. **MEDIUM, D14 against `retryTier`.**
   - `retryTier` already reruns once for a runner crash, a resource shortage (`failedOnShortage`) and slice pressure (`slicePressureOnly`). It can see all three in a farm result message.
   - The record does not say which host that rerun uses, or how it combines with D14's no-verdict local rerun.
   - Example: a no-verdict farm attempt, then a local rerun that crashes, gives two reruns. That breaks D14's bound of one local rerun per tier per call.
   - The record should say whether a farm crash or shortage rerun goes local, and state the combined rerun bound.

4. **MEDIUM, D15 against `chooseCap` and `longWait`.**
   - `chooseCap` and `longWait` in `internal/gatecli/detachfront.go` read the last 5 full calls per gate key from run records to pick the detached front's wait cap.
   - With farm and local records mixed, fast farm calls pull the cap short. A call that then runs locally hits the short cap.
   - D15 only splits `gate report` by host. The record should say whether `longWait` weighs records of every host or only the chosen one.

5. **LOW, D3 against the runproc end chain.**
   - `runproc`'s end sequence spares listed roles (`subjectPassSpared` in `internal/runproc/end.go`). Hub teardown, `lym cleanup` and hibernate end hub-owner processes by role.
   - The record names a new role but not whether hibernate or hub stop ends the listener, or whether it is spared.
   - After a hibernate the held farm connection is dead. The heartbeat covers that, but the record should place the role in the end sequence.

6. **LOW, D11 and D12 against priority tickets and wait records.**
   - Local waiters write a priority ticket (`gateslot/priority.go`) and a Wait record (`gateslot/wait.go`, read by `loomcli/reviewstatus.go`).
   - When D12 moves a lock-holder waiter to the farm, its local ticket must be dropped. Otherwise local lower-priority waiters stay held behind a call that is no longer queued locally.
   - A farm-queued call should still keep a Wait record, so review status shows it waiting.

**Paths traced**

- D7 and D8, stray check (`runTierChecked`, `run.go`): breaks, see finding 2.
- D8, prebuilt `lym` (`StripPrebuilt` in `gateEnv`; `runInvocations` adds `LYM_PREBUILT_LYM`): survives, because D8 rebuilds on the farm and the seam can drop the caller's path.
- D9, env layering (`gateEnv`, `WithTestCacheOff`, `runMarkerEntry`): breaks, see finding 1.
- D9, nested `LYM_GATE_SLOT` (`Lease.InheritEnv`): survives through D8's one-slot pool, provided the caller's lease entry is dropped, which the allowlist does.
- D10, the green record (`green.recordPass` in `run.go`): survives, since the caller writes it and D6 pins Go exact.
- D11, `slots: all` and `drain.lock` (`AcquireSlots`): survives, since both are local only.
- D11 and D12, priority tickets and Wait records: partially breaks, see finding 6.
- D14, `retryTier` and `recordFirst`: breaks the bound, see finding 3.
- D15, `gate report` (`report.go`, `WallSec` and wait sums): survives with D15's split.
- D15, `adoptcli/check.go` reading `WallSec`: survives.
- D15, `copies.go` taking the max `WallSec`: survives, since copies stay local.
- D15, `detachfront.chooseCap`: misreads, see finding 4.
- D15, `gate status` reading `pool.Holders`: survives with D15's addition.
- D3, runproc roles and end chain: silent, see finding 5.
- D9, `lymtemp` root through `os.TempDir`: survives under the `TMPDIR` redirect.

**Tool calls**

- grep for `ReadRunRecords`, `WallSec` and runproc role users: the readers of the record fields D15 changes were not in context.
- grep in `tierrun.go`, `strayfiles.go`, `green.go` and `lymtemp`: where the retry, stray and green paths sit relative to the seam.
- Read of `WithTestCacheOff`, `gateEnv`, `runMarkerEntry` and `chooseCap`: the env entries the caller adds, and the detach-cap reader.
