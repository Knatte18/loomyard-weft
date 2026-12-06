```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs and checked the result against the base code.

**Per function or branch: the case I ran, and the result**

- `farmcore.MayStartListener`: in a hub, plain worktree, farm on, listen set → false. The base inline condition in `run.go` also gives false. Correct.
  - The call in `run.go` maps `Plain` to `plainRoot != ""`, which is the base's `plainRoot == ""` negated. Correct.
- `farmcore.StartDue` / `startFarmInBackground`:
  - Zero `lastFarmStart`: `now.Sub(time.Time{})` saturates to the maximum duration, so ≥ `StartRetry` → due. Same as the base. Correct.
  - A last start exactly `StartRetry` ago → due, as the base `>=` gives. Correct.
  - A stamp in the future gives a negative span → not due, as in the base. Correct.
  - `FarmConnected` from `len(record.Farms) > 0` and `Redialing(now)` match the base. Correct.
- `farmcore.ListenRefusal` / `runFarmListen`:
  - Outside a hub: no config or token read, err is the earlier nil → `ListenOutsideHub` and the base text. Correct.
  - In a hub, `LoadConfig` fails → returns before the decision, as in the base. Correct.
  - Empty config file and farm off → `ConfigEmpty` checked first and `emptyFile` printed, as in the base. Correct.
  - Farm off with a missing token → `ListenFarmOff`. The token is now read earlier, but that read has no side effect. Correct.
  - Listen unset with a missing token → `ListenUnpaired`, the base order. Correct.
  - Missing token file → `*fs.PathError` → `TokenUnreadable`, and `unreadable` is set for the message. Correct.
  - Token "11" → non-PathError → `TokenInvalid`, and the message prints that same `err`, since nothing reassigns it between the read and the switch. Correct.
  - Valid token → `ListenServes` falls through to serve with `token` set. Correct.
- `farmcore.ListenerDrain` / `listenerDrainCause`: every case kept the base order.
  - `farmwire.Toolchain` has only `Language` and `Version` (`internal/farmwire/dependency.go:24`), so the struct comparison is equivalent.
  - Unread anchor (Language "") → `DrainNone`.
  - Provisioned `{}` with a current anchor → `DrainToolchainUnread`.
  - Another version → `DrainToolchainMoved`.
  - The final `panic` cannot be reached, because every `Drain` value is handled. Correct.
- `farmcore.RunBar` / `farmBar`: I compared each case with the base switch.
  - `FarmAsked` = host farm or upkeep. That is the base's `host != farm && !upkeepOnFarm` negated, so `KeptOffFarm` gives the same result.
  - `BarNone` → `dependencyCause()`, as the base's last case did.
  - VSTest with `ResultsFile` "" and 2 invocations → `BarCountedInvocations`, as in the base.
  - JUnit with 2 invocations → `BarResultsInvocations`.
  - Build-only vstest with 0 invocations → `BarBuildOnly`.
  - The `panic` cannot be reached. Correct.
- `farmchoice.go`'s `farmExpectBound` and `awaitedDial`: only the constant moved, with the same value. Correct.
- `getTheModulesItLacks` cleanup: it restores `go.mod` and `pkg/p_test.go` and removes `go.sum`, ignoring a missing file. Those are the only files the flow writes (`farmmodules_integration_linux_test.go:116-119`), and the cleanup is registered on the subtest's `t`. Correct.
- `TestFarmFlowsOnOneLiveFarm` / `writeBlockingFixture`: the `cut` package now exists for every flow. No tier's targets reach it but tier8's (`./cut`); tier5's `./...` runs in `sub`. Correct.
- `cancelAStalledClientAndCarryAPass`:
  - The stalled run and the run beside it are lease runs, which write no gate records.
  - `before` is taken after the commit and before the two calls, so `records[before:]` holds exactly their two records.
  - `records` sorts by `WaitStart`, so the new records sort last. Correct.
- `showAWaitThatMovesToThisMachine`:
  - The injected tier1 and tier9 records have a zero `WaitStart` and sort first, so the call's own record is last. Correct.
  - The lease is released at the end and again in cleanup, where the error is ignored. Correct.
  - It sets `gate.slots` to 1 on the shared hub and never restores it (finding 1).
- `rerunLocallyAfterTheServerIsCut`: the down-reason wait follows the same SIGKILL-of-the-server case the base status test checked. The listener's background start fires only at call start, while the farm was still connected. Correct.
- `TestFarmListenerLifeCycle`:
  - tier6 is now declared before `pair`, which matches the rule to declare before the listener starts.
  - The later flows use only tier6 and the tiers `declareTiersOfOneBuild` declares; the `build` key, tier4 and tier5 the removed helper set are not needed. Correct.
- `TestFarmListenAuthenticatesTheFarm`: `key` now decodes `token`, which is the one the listener serves. Correct.

**Findings**

1. LOW · design · `internal/gatecli/farmrun_integration_linux_test.go` in `showAWaitThatMovesToThisMachine` (the `setGateKey(... gateslot.SlotsKey, "1")` line, about 1072). The flow lowers the shared hub's local slots to 1 and never restores them, so the flows after it (`RerunsLocallyAfterTheServerIsCut`, `EndsARunOfALostListener`) run under a setting they did not choose. It is harmless today, since the local rerun needs one slot, but it is hidden coupling between flows on the shared rig. In the base the setting stayed inside the status test's own hub. Evidence: diff 004 lines 315-316. The modules flow, by contrast, restores its state with `t.Cleanup` (diff 003 lines 375-381).

No other correctness defects found.

**Tool calls**

- grep of the tier, `build`-key and `./...` usage in `farmrun_integration_linux_test.go`, plus the writes in `farmmodules_integration_linux_test.go`. My context lacked which tiers the lifecycle's later flows and the shared flows use, and which files the modules flow writes.

I created no throwaway repositories.
