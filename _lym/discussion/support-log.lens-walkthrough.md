```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens findings for the test-cut-dobby-batten decision record.

**D9 — BLOCKING: the refused-start case still waits on a real lock, so "0 sleep seconds" cannot hold if the rule stays tested.**
- `daemon.run` in `internal/dobbyengine/loop.go` picks its wait as follows:
  - a start that is not a re-exec uses `lock.ProbeGrace`, a constant of 250ms in `internal/lock/lock.go`;
  - only a re-exec uses the injectable `Deps.ReexecLockWait`.
- It then waits for real in `lock.AcquireWriteLockWithin`, which goes to `oslock`.
- The "pure rule" D1 can extract is only the choice of wait. The refusal itself (`ErrDobbyRunning`, the refusal log, `postRefusedReexec`) needs a lock that is really held.
- So a flow that keeps the case "another dobby holds the lock" on a normal start waits 250ms. That is a production duration, in a package this task does not touch.
- If the flow drops that case instead, the refusal rule is left untested, which breaks the Goal's "no rule is left untested".
- D9's "injected clock and wait fields" covers the re-exec path only.
- Fix: keep the refusal case on a re-exec start, with a tiny `ReexecLockWait`, and state that the normal start's refusal is reached only there. Or make the criterion "below the 3 seconds measured" instead of 0, and name the accepted wait.

**D5 / D10 — MEDIUM: "below 5462 git calls" does not prove the cut.**
- 5462 is the `latest` `tier1` reading from neve on 2026-12-19, not a baseline and not a merge-base figure.
- The same package's `tier2` baseline is 4319 git calls, and its latest `tier2` run was 4321. So readings of the package's git calls vary by about 1100 between tier runs.
- A change that cuts little could still come in under 5462.
- D10 says the before figures are "those of the merge base", but `lym gate report` gives the newest cost and the baseline, not a merge-base run.
- Fix: name the before source as the `tier1` reading of a stated run or date. Make D5's criterion a comparison against a merge-base run, or state the expected reduction.

**D1 / D5 / D8 — MEDIUM: catch-up "rows over error values" would hand-build another module's errors.**
- The catch-up classifier's inputs are errors produced by `fabricengine`, `fabriclayout` and `gitrepo`.
- `PATTERN-test-stand-ins` says another module's error "is provoked in the real module".
- A `tier0` row that builds those error values by hand is a new stand-in, which contradicts D8.
- Fix: the pure function takes a battencli-declared value, such as a failure kind. The one hub case proves the mapping from the real error to that kind.

**D2 / D7 — MEDIUM: a kept guard needs a fake that D2's criterion forbids outside the rig.**
- `TestBattenDriverDeps` (kept by D7) calls `newFakeReceiver`, which `run_test.go` declares. So does `TestBattenRecordsCommitSeams` in the same file.
- D2 names `flowrig_integration_test.go` as battencli's only rig, and its criterion says no other `_test.go` file declares a fake type.
- So the guard's fake must move into the flow rig file. The record does not say this, and D3's "`tier0` keeps only pure table tests and guards" hides that a receiver fake survives.
- Fix: say that the receiver fake moves into the rig and survives for the guard.

**D2 / D4 — LOW: dobbyengine's external-package test cannot get its fake from an internal rig.**
- `knockoff_relay_test.go` is `package dobbyengine_test` and declares `quietCreel`. It reaches its harness through `export_test.go`, which itself declares the `OperatorHalt` harness type.
- A `rig_test.go` in `package dobbyengine` cannot hold `quietCreel` for the external package unless it goes through an export.
- So D2's criterion, "no other `_test.go` file declares a harness or fake type", fails as written.
- Fix: allow `export_test.go` and the external test's own fake in the criterion, or move the test into the internal package.

**D3 — LOW: the "exported surface" criterion does not fit how the passes are driven.**
- The pass, knock-off and stall harnesses drive unexported pass drivers inside the package.
- The only exported entry is `Run(ctx, geom, deps)`, which is the whole loop.
- Requiring every dobbyengine flow to drive the exported surface would push each pass flow through the loop and its lock (see the D9 finding).
- Fix: say "the package's pass and loop entry points".

**D10 — LOW: wrong reason given for the whole-package run.**
- The record says only a whole-package run prints a cost line. In fact every `testmain.Main` binary prints one.
- What `PATTERN-test-speed` restricts to whole-package runs is which runs set a baseline.

**Each decision, the case walked, and the result:**
- D1, dobbyengine's fast-lane start rule split into a pure function: met. The catch-up classification case is broken, as above.
- D2, moving battencli fakes into the flow rig: broken by `newFakeReceiver` (above).
- D3, dobbyengine's pass flow: held, with the LOW finding above.
- D4, `stallchain_test` and `knockoff_relay_test` moved to `tier0`: held. Neither spawns, and `stencilkit.SeedInto` only writes files.
- D5, the beamflow subtest for the fork precondition: held. The D5 measurement criterion is weak (above).
- D6, a wording pin such as `TestRowStopNotice` deleted: held.
- D7, the guards kept: held, apart from the fake dependency above.
- D8, the preamble update: held. The error-value stand-in is the finding above.
- D9, the lock re-exec case: broken (BLOCKING above).
- D10, the figures: weak, as above.

Tool calls I made:
1. grep of `driverdeps_test.go`, `wire_seams_test.go`, `internal/lock`, `loop.go` and the knock-off relay test's package line: to learn which fakes the kept guards use, the lock grace, the wait field and the test package. My context did not hold these.
2. `loop.go`, the lines around `Run` and `run`: to see how the lock wait is chosen. My context lacked the code.
3. grep of the lock package and costkit: to see how costkit counts sleep. My context lacked the measurement mechanism.
4. grep for the `AcquireWriteLockWithin` wait mechanism: to find how the lock waits.
5. `lock.go`, the lines around `AcquireWriteLockWithin`: to confirm the wait is delegated to `oslock`.
