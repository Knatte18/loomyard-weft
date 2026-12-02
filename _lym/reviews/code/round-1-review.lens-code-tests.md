```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, name the test that would fail if it broke.

**Behaviours and the tests that pin them**

1. `DefaultTiming`'s one-minute silence bound: pinned by `TestConn/DefaultTimingBeatsEveryFiveSecondsAndWaitsAMinute` (`internal/farmwire/conn_test.go:343`).
2. `Hello` gains the `threads` JSON key: pinned by `TestDecodePairing`'s field list (`internal/farmwire/pairing_test.go:323`).
3. The farm server fills `Hello.Threads` from `Options.Threads` (`farmserve/dial.go:186`), and `lymfarm` sets it to `runtime.NumCPU()`: no test.
   A break only leaves a farm run on this machine's settings; it lands no wrong code and loses no data, so this is no finding.
4. The listener records the `Hello`'s thread count on the held farm (`accept.go:209`): pinned by `TestRun/AFarmIsRecordedSentTheCandidatesAndRecordedLostWhenItLeaves` (`farm.Threads != 16`, `run_test.go:142`).
5. `drop` records `Lost` with its machine and time: pinned by the same subtest (`run_test.go:150`).
6. `hold` clears `Lost`: pinned by the same subtest (`run_test.go:157-158`).
7. `State.Redialing` inside and past `RedialGrace`: pinned by the same subtest (`run_test.go:150,153`).
8. `listenerLeaser.Farm` returns an error wrapping `errFarmRedialing`, or "no farm is connected" once the grace has passed: pinned by `TestFarmAfterRedial`'s two rows (`farmchoice_test.go:658-659`).
9. `farmAfterRedial` waits until the farm is back and prints one line first: pinned by `TestFarmAfterRedial/AFarmLostAMomentAgoIsWaitedForUntilItIsBack`.
   Its cancelled-context path has no row; that is a single branch and no finding.
10. `placeTier` waits out the redial before it weighs the machines, and returns code 1 on a cancelled call: none.
    The call itself is covered only through `farmAfterRedial`.
11. `placeTier` makes the farm request again when it fails while the farm is redialing (`farmchoice.go:110-116`): none. This is finding 2.
12. `placeTier`'s ticker branch keeps the last farm view while the farm is redialing (`farmchoice.go:120-125`): none. This is finding 2.
13. `farmTierRun` takes the tier's entry or else the thread count, and with neither keeps this machine's settings: pinned by `TestFarmTierRun`'s rows (`farmattempt_test.go:437-441`).
    The same rows pin that `GOMAXPROCS` is replaced only where the tier's env sets it, and that the caller's run is left unchanged.
14. The thread count travels `placed` → `runGreenAware` → `runFarm` → `farmTierRun` (`farmchoice.go:602`, `run.go:730`, `farmroute.go:790`): no test.
    The `{parallel}` value in the prebuild (`PrebuildParallel`) is not asserted either.
    Not critical, so no finding.
15. A local rerun after a farm attempt keeps this machine's settings: no test of its own.
    `rerunAfterFarm` takes the unchanged `run` by construction, so no finding.
16. `gate.farm.tier_parallel` decodes counts, including a string a `--set` writes, and refuses 0: pinned by two `TestLoadConfig` rows (`config_test.go:922-926`).
17. The template's empty `tier_parallel` map: pinned by `TestRereadListenerConfig` (`farm_test.go:363`).
18. `gate.farm.tier_parallel` classified as a machine key: `TestModules_EveryTemplateKeyClassified/gate` is meant to pin it, but it now fails because the diff did not update its list. This is finding 1.

**Findings**

1. BLOCKING · consistency · `internal/configreg/configreg_test.go:291`
   - Summary: the diff classifies `farm.tier_parallel` as `CategoryMachine` but leaves `wantMachineKeys` for gate at `["farm.listen", "slots", "tier_parallel"]`.
     `TestModules_EveryTemplateKeyClassified/gate` therefore fails at tier0.
   - Evidence: `internal/gateslot/config.go:252`, and `lym gate test ./internal/configreg` output `configreg_test.go:309: gate MachineKeys = [farm.listen farm.tier_parallel slots tier_parallel]; want [farm.listen slots tier_parallel]`.
   - Fix: add `"farm.tier_parallel"` to the gate row.
2. MEDIUM · design · `internal/gatecli/farmchoice.go:110-125`
   - Summary: no test would catch a break in the request-failure path of the redial fix.
     That path makes a failed farm request again once the farm is back, and keeps the farm's last view while it redials.
     It is the case the bug report names, a call in the redial gap that falls back to this machine.
   - Evidence: `TestFarmAfterRedial` calls only `farmAfterRedial` (`farmchoice_test.go:701`).
     A search of `internal/gatecli/*_test.go` finds `placeTier` reached only by `TestRunFarmFallsBackAndRerunsLocally` (`farmroute_integration_linux_test.go:73`), which has no redial case.
   - Fix: add a row to that integration test, or to a `placeTier` test, in which the farm drops while its request waits and dials again.
     Assert that the run is granted on the farm, not placed locally.

Tool calls:
- A search of `internal/gatecli`, `internal/farmserve` and `farmkit` tests for `placeTier`, `errFarmRedialing`, `Threads` and `runFarm`: the manifest did not show which tests reach those paths.
- A read of the test functions and leaser stand-ins in `farmroute_integration_linux_test.go`: I needed to see whether that test covers a redial case.

I created no throwaway repositories.
