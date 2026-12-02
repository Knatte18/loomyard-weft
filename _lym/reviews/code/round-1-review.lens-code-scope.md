```yaml
lens: code-scope
outcome: reported
```

Task: map the diff's changes to the decisions in the decision record (the code-scope lens).

**Per change → decision**
- **C1** (`internal/farmserve/runner.go:27`, `doc.go:194-195`, and the `SHELL` pin at `runner_integration_linux_test.go:238`): the runner's `SHELL` is now `/bin/bash`. This builds Goal point 1. Commit 2f4426860, which rewraps the `runShell` comment, is a follow-up that C1 forces.
- **C2** (`internal/proc`): `ErrNoUserBus`, the early return in `capProcessMemoryPlatform`, and the doc lines in `doc.go`, `processscope.go` and `memorycap.go`. This builds Goal point 3: it is how reed tells the no-user-bus case apart.
  - The rewritten test (`TestCapProcessMemory_AHostThatCannotReachTheUserManagerIsACapError`) is forced by C2. The old test's "is not on PATH" assertion would hit the new early return on a host with no bus, so the old case survives as the `NoBusctlOnPath` row.
- **C3** (`internal/reedengine/panememory.go:52-55`): an Info log when the error wraps `ErrNoUserBus`. This builds Goal point 3. The new row and the level assertion in `panememory_test.go` are forced by C3.
- **C4** (`internal/loomcli`): `loggedInAccountEnv` and its use in `TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps` and `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver`. This builds the Added after Discussion entry ("Account-reading tests seed their own registry"). Dropping `t.Parallel()` in the in-process test is forced by C4, because `t.Setenv` panics under `Parallel`.

No change traces to no decision. The diff makes no tier, farm-routing or gate-config change.

**Per decision → changes**
- **Goal 1** ("SHELL=/bin/bash, pinned by `ACommandGetsTheRunsEnvironmentOverTheSentOne`"): C1.
- **Goal 2** ("TestRunnerMode and account tests run locally"): the added entry overrides it. The account tests become hermetic (C4) and `TestRunnerMode` needs nothing. No change was made, which is correct.
- **Goal 3** ("no-memory-cap warning never reaches output a caller parses as JSON"): C2 and C3. They build it only partly; see F1.
- **Goal 4** ("farm switched off, orch checks later"): needs no code. No change, which is correct.
- **Added entry** (account tests seed their own registry): C4.

**Findings**

- **F1.** Severity LOW, class `scope`. Location: `internal/reedengine/panememory.go:56`.
  - Summary: Goal point 3 says the no-memory-cap warning *never* reaches output a caller parses as JSON. The diff quiets only the no-user-bus case. On a host that has a user bus but where the cap fails (busctl missing, scope refused, no memory controller), `logger.Warn` still writes the same line to stderr. A verb's caller that reads combined output then still gets it beside the envelope.
  - Evidence:
    - The Warn path is unchanged at `panememory.go:56`. The change description states "every other cap failure stays a warning" (`_lym/landing/summary.md`).
    - The failing caller parses combined output: `internal/loomcli/smoke_recordseedresume_test.go:107-112` runs `runLymVerb(...)` and then calls `decodeEnvelope(t, []byte(out))`.
  - Why only LOW: the board entry's "Seen" section ties the failure to a farm run having no user bus, and that case is fixed.
  - Fix: either keep the narrowing and let the handler judge it against the Goal's wording, or keep the warning out of output a verb caller parses (for example, a verb that emits JSON does not log the no-cap cause at Warn).

Throwaway repositories created: none.

Tool calls:
1. Grepped `internal/loomcli` for `TestRecordSeedStuck` and the resume test's output parsing, to check Goal point 3's "output a caller parses". My context lacked how that test reads the verb's output.
2. Read `internal/loomcli/smoke_recordseedresume_test.go:95-140`, to confirm the test decodes the resume verb's output as one envelope.
