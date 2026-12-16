---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: internal/dobbyengine/loop_test.go#TestRun_FreshStartRespawnsTheChildOfACutRun
    summary: The new test adds stand-ins for other repository modules that PATTERN-test-stand-ins forbids for a new change, and no Pattern-Departure trailer or ruling covers them
    fix: "Parent's call, with two choices. (a) Accept the stand-ins for this one cross-module pin the record asks for, recorded as a ruling on this run, and the fixer then adds nothing. (b) Rebuild the test with fewer stand-ins: drop the hand-written spawn-confirmation marker at loop_test.go:1023-1026, since an absent marker reads unconfirmed as the cut pass's foreign-pid marker does (innerrun_spawnconfirm.go:31-38, spawnConfirmed), and read the child status through the production reader state.ReadJSON[shedengine.Status] over a status file written by the status record's own writer instead of the hand-built ReadStatus closure. Unverified: whether an exported writer of the child's shed status exists that a dobbyengine test may call. Even under (b), DriverStrand (reed's directory rows, battencli/wire.go:1320), Spawn (battencli's loom-session spawn, wire.go:1485-1491) and SpawnPass (beamcli/dobbydeps.go:524, replaced by an in-process row.Call) stay stand-ins that a tier0 test cannot replace with the real module, so (b) narrows the departure and does not remove it; the pattern's own way out, moving the test into the module it crosses into, cannot hold a pin that spans dobbyengine and battenshed."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/loop_test.go:1047
    summary: A Run-Shed row error is turned into a failed pass exit that nothing asserts on, so a row that respawns the child and then fails hard still passes the test
    fix: "In the SpawnPass closure of TestRun_FreshStartRespawnsTheChildOfACutRun, record the error row.Call returns into a variable declared beside `continued`, and after h.run assert it is nil with a message such as `t.Errorf(\"Run-Shed row Call() = %v; want nil\", rowErr)`. Unverified: that the test still fails once the code it covers is broken; the existing childSpawns and continue-flag assertions stay as they are."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/loop_test.go:1023
    summary: The cut pass's pid is hard-coded to 1, which reads as this process's own confirmation if the test binary ever runs as pid 1, where the sibling battenshed tests use os.Getpid()+1
    fix: "Replace the `const cutPassPID = \"1\\n\"` and its use in the marker write with the content `strconv.Itoa(os.Getpid()+1) + \"\\n\"`, as battenshed's innerrun_test.go builds its foreign-pid marker (pidMarker(os.Getpid() + 1)); add the strconv import to loop_test.go if it is not already there. Moot if F1 is settled by dropping the marker."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/loop_test.go:1038
    summary: The DriverAlive stub is never called for a running child, so it is dead setup that suggests it carries the dead-driver case
    fix: "Delete the `DriverAlive: func(context.Context) (bool, error) { return false, nil },` field from the InnerRunDeps literal in TestRun_FreshStartRespawnsTheChildOfACutRun; DriverStrand returning battenshed.ChildDriverDead alone sets up the dead driver, and only the done arm calls DriverAlive (deps.go, InnerRunDeps.DriverAlive doc)."
---

### [BLOCKING] New test adds stand-ins for other modules without a ruling

**Location:** `internal/dobbyengine/loop_test.go#TestRun_FreshStartRespawnsTheChildOfACutRun`

**Issue:** `PATTERN-test-stand-ins` says a test never hand-writes another module's state or records, and a fake in a seam another module fills in production simulates that module. It also says that no change adds a stand-in the rule forbids.
The new test does several of these:
- it hand-writes battenshed's spawn-confirmation marker;
- it returns a hand-built `shedengine.Status` from `ReadStatus`, which production fills with `state.ReadJSON` (`battencli/wire.go:1492`);
- it fakes `DriverStrand`, `DriverAlive` and `Spawn`, which battencli fills;
- it replaces `SpawnPass`, which beamcli fills with a `lym batten run` process, with an in-process `row.Call`.

No `Pattern-Departure:` trailer names the entry, and the record holds no ruling.
The pattern's way out is to move the test into the module it crosses into, but that cannot hold a pin across two modules.
That pin is what the parent's `Added after Discussion` entry asks for, so the choice is the parent's.
Both halves are already pinned separately:
- the dobby half by `TestDrivePasses_ExitHandling`, case "a dobby start owes every listed run a full pass and a re-exec owes none";
- the row half by `TestInnerRun_SpawnsUntilASpawnIsConfirmed`, row `RunningConfirmedByAnEarlierPidSpawns`, and `TestInnerRun_AdoptsARunningChildWithADriver`, row `DeadStrandWithAFreeLockSpawns`.

### [LOW] A failed Run-Shed pass still passes the test

**Location:** `internal/dobbyengine/loop_test.go:1047`

**Issue:** The `SpawnPass` stub turns a `row.Call` error into `PassExit{Code: 1}`, and the test only checks the continue flags, the child spawn count and the dobby's notices.
`Call` has hard errors after the spawn, such as a status read failure or a spawn that returned success but left no status file (`innerrun.go`).
A row that spawned and then failed one of these would still give `childSpawns == 1` and `[false]`, so the test would pass over a broken resume.

### [LOW] Hard-coded pid 1 for the cut pass

**Location:** `internal/dobbyengine/loop_test.go:1023`

**Issue:** `spawnConfirmed` compares the marker's pid with `os.Getpid()` (`innerrun_spawnconfirm.go:31-38`).
The fixed `1` is a foreign pid unless the test binary runs as a namespace's init.
The battenshed tests that pin the same case build the marker from `os.Getpid() + 1`, which is foreign in every environment.

### [NIT] Dead DriverAlive stub

**Location:** `internal/dobbyengine/loop_test.go:1038`

**Issue:** Only the done arm calls `DriverAlive`.
For this running child the stub is never reached, so it tells the reader it carries the dead-driver setup when `DriverStrand` alone does.

## Rejected

- Test economy, duplication: the new test composes two halves that existing tests already pin, `TestDrivePasses_ExitHandling` and the battenshed `TestInnerRun_*` rows. The parent's `Added after Discussion` entry asks for exactly this composed pin, and no existing test holds the composition, so a duplication finding would argue with the answer key.
- Scope: the diff touches only the test file, and the commit message and change description state the no-production-change departure as the record words it. No Root-Cause trailer is due, since the record says no bug is fixed.
- Merge danger: `two-way` with blast radius `tests` fits a test-only diff that changes no record, config or outward push.
- Names of the tooling in the change description: `lym beam stop --all` is this repository's own subject, so it is not flagged.
- The notices assertion covers only the dobby's own Notice seam: the row's Notify is nil, so the row posts nothing, and the record's "with no orch" is about the dobby needing no orch to resume, which the assertion and the absence of any orch seam pin.
- The test is not a real pin: rejected. A live driver strand, a marker naming this process's pid, no pass and a continue pass each make it fail. Only removing the marker leaves it passing, since an absent marker also reads unconfirmed, and F1's choice (b) rests on that.
