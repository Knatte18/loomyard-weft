---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/smoke_drivingsurface_test.go:152
    summary: Each scenario's account temp dirs are created after registerBootstrapTeardown, so their removal runs before the teardown kills the Go driver and waits for fixture processes, and a driver still writing its ledger there can fail the TempDir cleanup
    fix: "In each of the four scenarios of TestSmokeStatusStrandAcrossDriverSeeds, create the env right after newWiredPairFixture and before registerBootstrapTeardown, so t.Cleanup's last-in-first-out order removes the temp dirs after the kills and the fixture-process wait. In the go driver scenario move `env := scenarioEnv(t)` from line 152 to directly after line 149. In the resume-names scenario move it from line 225 to directly after line 222. In the llm driver scenario move it from line 348 to directly after line 345. In the runs-strand scenario add `env := scenarioEnv(t)` directly after line 263 and pass `env` in place of the inline `scenarioEnv(t)` at line 292. Unverified: that a run reproduces the removal race; the order is read from smoke_test.go:93-106 and Go's testing cleanup order."
---

### [MEDIUM] Scenario temp dirs are removed before the teardown stops the processes that write them

**Location:** `internal/loomcli/smoke_drivingsurface_test.go:152`, and likewise `:225`, `:292` and `:348`.

**Issue:** `t.Cleanup` runs last-registered-first.
`registerBootstrapTeardown` (`internal/loomcli/smoke_test.go:87-107`) registers the fixture-process wait and the kill of the Go driver, watchdogs and reed,
and its own comment states it must run before a temp dir its processes write into is removed.
The new `scenarioEnv(t)` calls come after it, so the scenario's `HOME` and `XDG_STATE_HOME` temp dirs are removed first.
`loom resume` leaves a detached Go driver running under the scenario env, and its launches write the account registry and session ledger under the state dir.
A write during `os.RemoveAll` leaves the directory non-empty, and Go's testing package reports `TempDir RemoveAll cleanup` as a test error on Linux.
Before the diff these writes went to the package-wide state dir, removed only when the package exits, so the race is new.
The window is narrow, but the task exists to remove an intermittent failure from this test, and reordering one line per scenario closes it.

## Rejected

- Doc comment lines 118-119 on `TestSmokeStatusStrandAcrossDriverSeeds` read as past-tense incident narrative. Rejected: they state why the scenarios need their own state, which is the non-obvious reason for the code, the repository states no rule against them, and they name no tooling.

## Focus verdicts

- Every `runLoomCLIWithEnvNoFatal` call: none still runs under bare `skipWalkPush`; `runInto` appends the extra env after `os.Environ()`, so the scenario `HOME` and `XDG_STATE_HOME` win, and `skipWalkPush` holds neither key. Not a defect.
- The inline `scenarioEnv(t)` at the runs-strand scenario's `loom start`: that scenario runs one verb, so a fresh home per call costs nothing. Not a defect on its own; F1 moves it for cleanup order.
- `t.TempDir()` lifetime and env order: the dirs belong to the scenario's `t`, so they outlive its sequential subtests and every verb subprocess, which `runInto` waits on; the defect is their order against the bootstrap teardown, raised as F1.
- `Root-Cause:` trailer of `a1663a66d`: it names the shared session ledger, which the diff removes. The body's figures hold against the current code: `reservationLapse` is ten minutes (`claudeengine/forecast.go:26`), `fallback_cap` is 2 (`claudeengine/template.yaml:27`), and the 15-to-60-second asks in the change description match `accountRoomWaitBase` and `accountRoomWaitCeiling` (`shuttleengine/accountroom.go:20-23`). Not a defect.
- New doc comment on the test: it names no tooling; see Rejected.
