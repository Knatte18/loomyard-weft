---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/smoke_test.go#TestSmokeBootstrapLifecycle
    summary: Dropping TestSmokeRunStandalone removes the only check that the driver's read-gate refusal of a poisoned status file leaves that file unwritten, and no Loosened-Check trailer names it.
    fix: "In the subtest \"died driver proceeds to the success envelope and logs why\" of TestSmokeBootstrapLifecycle, after the readDriverLogContaining(loc, \"invalid state\") check, read the status file with state.ReadJSON[shedengine.Status](shedrun.StatusFile(loc, shedrun.SelfRunID), shedrun.StatusLock(loc, shedrun.SelfRunID)) and fail unless it is found with State == \"poisoned\", naming that a refused read gate must never persist over the run's status record. loomshed.Seed refuses a found file without writing (internal/loomshed/seed.go:51-53), so the bootstrap leaves the poisoned state in place. Unverified: that no other process the start spawns, such as the watchdog, writes the status file in that window, and that the assertion fails once the read gate is made to persist."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:12
    summary: The change description says TestRunFarmAttempt loses only rows other farm tests cover, but no remaining test drives a drain refusal after the lease or checks a farm run's transfer and wall seconds.
    fix: "In _lym/landing/summary.md, change line 12 to say TestRunFarmAttempt drops rows other farm tests cover and corners nothing critical rests on. In the drain bullet, say no other test drives a drain refusal after the lease is granted, since a refusal there only falls back to a local run. In the go test bullet, add that the passing row's transfer and wall-time figures go untested, since a wrong timing figure lands no code."
---

The decision record holds the board entry alone, and its Idea asks for deletion-only cuts of `internal/gatecli`'s farm integration tests and then `internal/loomcli`, with `internal/fabricengine` left out.
The diff matches that.
It touches only `_test.go` files of those two packages, deletes no helper another test still needs, and `go vet ./internal/gatecli ./internal/loomcli` is clean.
The merged tests keep every assertion of the tests folded into them, and two of them get stricter:
the carried-pass check now also asserts the first run passed,
and the driver strand test's second start now asserts an ok envelope.
The change description's `two-way` door and `tests` blast radius are correct for a test-only change.

### [MEDIUM] The read-gate no-persist check is gone with the standalone run test

**Location:** `internal/loomcli/smoke_test.go#TestSmokeBootstrapLifecycle`

**Issue:** The removed second subtest of `TestSmokeRunStandalone` compared the status file byte for byte after `lym loom run` refused a poisoned file, so a read gate that persisted over the record would fail it.
The lifecycle test's died-driver step reaches the same read-gate refusal through the spawned driver, as the commit says, but it checks only the driver log and the bootstrap lock.
No `internal/shedengine` test drives an invalid state through `stepLocked`'s read gate (`internal/shedengine/run.go:211-219`).
A persist there would overwrite the run's status record, which is the critical case the test-economy rule keeps a test for.
No commit in the range carries a `Loosened-Check:` trailer for the removed assertion.

### [LOW] The change description says every dropped attempt row is covered elsewhere

**Location:** `_lym/landing/summary.md:12`

**Issue:** The drain-refusal rows checked a fallback with no record when the farm drains after the tree is sent or before the run starts.
`TestFarmListenerStartsOnceAndDrains` checks only a lease refused while draining (`internal/gatecli/farmrun_integration_linux_test.go:451`).
The passing row's `TransferSec` and `WallSec` assertions have no other test, and `internal/gatecli/farmattempt.go:354` sets that field.
Dropping these corners is what the Idea asks for, and neither is critical.
The description's claim that other tests cover them is wrong, and commit `c512a4160`'s message repeats it.

## Rejected

- code-affected-set, LOW, commit `ce721052d`: says the wrong-parent claim overstates the pre-bootstrap test. The message says that test also drives the wrong-parent seed, and it does (`internal/loomcli/smoke_prebootstrap_integration_test.go:302-341`), checking the refusal and the way forward it names. Following that way forward guards nothing critical.
- code-scope, NIT, `TestBlocksOnTheFarm` reuses `gateCall`: this deletes a duplicate struct in the same file as the merge that moved `gateCall`, so it is deletion of test code and in scope for the Idea.
