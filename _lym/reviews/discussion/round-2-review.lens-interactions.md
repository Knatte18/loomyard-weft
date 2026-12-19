```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked the record's decision pairs, and each acceptance criterion against the decisions it touches.

**Pairs checked:**
- D1 × D3 (battencli): broken. D3 keeps one wiring test with a case only for each rule D1 moves, and D1 names six wired tests out of about 26.
- D3 × D6 × Goal (battencli wired `tier0` tests): broken. This is finding 1.
- D2 × D3 × D7 (battencli `tier0` rig: receiver fake, wiring test, `TestBattenDriverDeps`): held for what they name. The rig does not account for the other tests over `newFakeReceiver` (finding 1).
- D2 × D10 (moving outliers into the flow rig against the hub-copy count): held. No battencli test file calls `hubforge.CopyHub` or `hubforge.CopyRegistered` except the rig's wrappers, and only `beamHub` calls `copyRegistered`. Moving outliers into the rig does not change the count.
- D5 × D10 × D5 criterion (catch-up table to D1 rows plus one hub case per kind, counted once per row): held.
- D1 mapping clause × D8 × D4 (dobbyengine and battenshed flows stay `tier0` over standing fakes): broken. This is finding 2.
- D1 "the loop's choice of lock wait" × D9 fresh-start wait field and its zero rule: held. A D1 row over the choice can pin both zeros.
- D9 kept steps × D9 criterion (lock wait ≤500 ms, sleeps ≤500 ms, refusal hold ends with its step): held. The steps use a 400 ms `ReexecLockWait`, a ~100 ms hold and `holdLoopLock`'s `t.Cleanup`.
- D9 criterion × the kept "pid with other ticks is a fresh start refused" subtest (`loop_test.go:481-499`, `ReexecLockWait` of 10 minutes): held. The criterion bars that wait, and the rule stays in `TestReadsAsReexec`'s `OwnPidOtherTicks` row and the fresh refusal step.
- D9 × D3 loop flow (steps sharing a lock path): held. D9 says each step holds the lock only for its own run.
- D4 × D10 (dobbyengine reports no `tier1` row): held.
- D8 × D2 (relay flow's own creel fake, "fakes already used"): held.
- D6 refusal assertion × D3 battencli wiring test ("asserting that `battenCLI` calls the function and acts"): held, as long as a wiring case that reaches a refusal asserts its message.
- Constraint ratchet (`arm.go`, `wire.go`, `innerrun.go`) × D1 splits: held. D1 places functions in the package, not the file.
- Constraint `PATTERN-test-only-code` × D1: held.

**Findings:**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md`, D3 battencli bullet (lines 62-65).
   - Summary: D3 keeps only three kinds of battencli `tier0` tests: pure table tests, the D7 guards, and one wiring test with a case per rule D1 moves. D1 names six of the roughly 26 wired `tier0` tests built over `newFakeReceiver`. The other 20 can neither stay under D3 nor go under D6, which needs a row or flow that covers them. So D3 conflicts with D6 and with the Goal's "No rule is left untested".
   - Evidence: a grep of the tests that call `newFakeReceiver` (`internal/battencli/run_test.go:64`) finds, among others:
     - `run_test.go`: `TestRunCmd_ResumeDispositions` (:257), `TestRunCmd_HeldRunLockRefusesNamingTheLockPath` (:586), `TestRunCmd_StateDoneRefusesNamingTheRunDir` (:553)
     - `owner_test.go`: `TestOwnerPreflight_TeardownResume` (:183), `TestPreflightRunOwner_RemoveFollowUp` (:280)
     - `continue_pass_test.go:287` `TestBattenPreRun_ResumeStartsThePusher`
     - `catchup_test.go:17` `TestDetachNotice_IsPostedOncePerDetach`
     - `awaiting_test.go:15` `TestAwaitingStatusArmsWithoutRefusal`
     - `driverdeps_test.go` `TestBattenRecordsCommitSeams`
     - `pausehold_test.go:166`, `:185`
     - `step_test.go:35`, `:188`
   - Only `readoptflow_integration_test.go` and `catchupflow_integration_test.go` name owner-preflight or detach paths in `tier1`.
   - Fix: in D3's battencli bullet, either let the wiring test take one case per wired `tier0` test that D6 cannot delete, or name each such test's home.

2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D1 (lines 35-36).
   - Summary: D1 has a rule whose input is another module's error map to a package kind, with the mapping "proven by a kept flow over the real module". D3, D4 and D8 keep the dobbyengine and battenshed flows `tier0` over standing fakes, so no flow over the real module exists for those packages. One candidate is battenshed's create retry and cancel classification, which reads errors with `errors.As` (`internal/battenshed/create.go:149-158`). Its mapping would rest on a fake's hand-built error, against D1's own bound.
   - Unverified: which package declares the error types at `create.go:149-158`.

**Tool calls:**
- `git log -p` of `decision-record.md`, to find the changed hunks. It returned nothing; the record has no commit history.
- Grep for direct `hubforge` copy calls and wrapper calls in battencli test files, to check the D2 × D10 count.
- Lists of `func Test` in the other battencli test files that use `newFakeReceiver`, because the manifest covered only the five D1-named files.
- An awk map from each `newFakeReceiver` call to its test, plus a grep for those paths in the `tier1` flows, to find wired tests with no home.
- Grep of `errors.Is`/`errors.As` in battenshed and dobbyengine production code, to check whether the D1 candidates take other modules' errors.

I created no throwaway repositories.
