---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/report.go#runReport
    summary: The record asks that farm-first placements show in lym gate report, but the report reads no placement field, so only the run record JSON carries farm_first, and the change description's claim that the report shows what placed a run is false.
    fix: "In internal/gatecli/report.go, add a farm_first_runs count to reportGroup and increment it in runReport's counting branch, where group.runs/carried/partlyCarried are counted, when record.Placement != nil && record.Placement.Choice != nil && record.Placement.Choice.FarmFirst. Print it in each row beside the existing totals, and add one sentence to reportCmd's Long help and runReport's doc comment saying farm_first_runs counts the tier runs farm-first placed on the farm. Add one record with a farm-first placement to the existing report test's records and expect the count in its row. Unverified: the exact name of the row-printing code and of the report test, which this review did not read past runReport's counting loop."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmroute.go:283
    summary: The trace line of notePlacement logs pinned from the choice record but not the new farm_first, so a farm-first pick reads in the trace as one the finishes decided.
    fix: "In notePlacement, internal/gatecli/farmroute.go:283, add \"farm_first\", choice.FarmFirst right after \"pinned\", choice.Pinned in the fields list."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/run.go:536
    summary: The execution.placeOn comment still lists auto, local or farm; the record asks every text listing beam.gate_host's values to gain farm-first.
    fix: "Change the comment at internal/gatecli/run.go:536 to read: placeOn is where the call's tier runs go: auto, local, farm or farm-first."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/beammodes.go#readFarmSetting
    summary: readFarmSetting handles an error from TaskSettingChain with an empty slug that cannot occur, since an empty slug returns primeOnlyChain(prime) with a nil error.
    fix: "In readFarmSetting, internal/hubgeom/beammodes.go, replace the TaskSettingChain(prime, \"\") call and its error branch with return readBeamSetting(primeOnlyChain(prime), dobbyengine.GateHostKey); primeOnlyChain is in the same package (internal/hubgeom/tasksetting.go:131). Keep the doc comment's sentence that a failed read is marked unread with a warning, since the farmEnabledSetBy error path and readBeamSetting still do so."
---

### [MEDIUM] lym gate report does not show farm-first placements

**Location:** `internal/gatecli/report.go#runReport`

**Issue:** The record's fourth change bullet reads: "The placement record names `farm-first` as what decided, so `lym gate report` and a run record show it."
The diff adds `farm_first` to `ChoiceRecord` (`internal/gateslot/chooser.go:132`), so the run record carries it.
`lym gate report` totals records per slug, gate key and host and reads no placement or choice field (`internal/gatecli/report.go:39-56`, `runReport` at 226-300), so the report shows nothing of it.
The change description says "a run record and the report built from it show what placed the run", which the diff does not bear out.
Raised by the affected-set and scope lenses; merged here.

### [LOW] The placement trace leaves out farm_first

**Location:** `internal/gatecli/farmroute.go:283`

**Issue:** `notePlacement` logs `pinned` and every figure of the weighing but not `farm_first`.
A farm-first pick then reads in the trace as a weighed one whose figures may favour this machine.

### [LOW] The placeOn comment keeps the three-value list

**Location:** `internal/gatecli/run.go:536`

**Issue:** The comment reads "placeOn is where the call's tier runs go: auto, local or farm."
The record's first change bullet asks every help and doc text listing the values to gain `farm-first`; a tree-wide grep for the old list matches only this line.

### [LOW] Unreachable error branch in readFarmSetting

**Location:** `internal/hubgeom/beammodes.go#readFarmSetting`

**Issue:** `TaskSettingChain` returns `primeOnlyChain(prime), nil` for an empty slug (`internal/hubgeom/tasksetting.go:26-28`), so the warning and unread return after it never run.
The repository's code rules forbid a path for a state the code's own guarantees rule out.

## Focus verdicts

- `farmHasFreeSlots`: matches the record.
  A queued request below the run's priority is not ahead of it, since the farm inserts a request ahead of every lower-priority one and grants from the head.
  Skipping the run's own entry by worktree and tier matches `farmWait`.
  The one-second take marks a holder past its expected end busy, and a multi-slot run and a run asking every slot resolve correctly through `slotsFor`.
- `ChooseMachine`: `Choice.FarmFirst` cannot be true on a pinned choice, since `weighMachines` sets `Pinned` only for `farm` and `FarmFirst` only for `farm-first`, nor on the no-farm early return.
  A farm-first move to the farm skips the margin; a move back takes the margin as under `auto`, so no churn beyond `auto`'s.
- `weighMachines`: tier0 gets `FarmFirst` false, and a tier with `farm: false` is stopped by `farmBar` before `placeTier`, on every path.
  The `run.number > 0` filter has no test; it guards nothing critical, so no finding.
- `moveLine` and the record: a farm-first move names farm-first, and a first placement records it through `Placement.Record`.
  `lym gate report` does not render it: F1.
- The values list: F3 is the one stale listing.
- `readFarmSetting` and `farmEnabledSetBy`: the layer mapping is right, the template is not among `configengine.Layers`, and adding `GateHostKey` to `BoardSettingKeys` is needed and enough, since `gate.farm` was already listed. F4 is the one defect.
- The Farm row: bold for the root and italic with `(default)` or `(machine)` match `settingText`'s use in the beams' table, and the renamed test checks the intake and farm rows its name and comment claim.
- Test economy: the three extra `TestChooseMachine` rows are rows of the existing table test, each pinning one branch of `farmHasFreeSlots` (queued ahead, hold, move from a local wait), and the record test gains one row; none duplicates another test.

## Rejected

- The correctness lens's finding that the run record's `farm_first` reflects the last weighing rather than the one that started the granted wait: `last` is the run's record by existing design (`internal/gatecli/farmchoice.go:83,122-124`), kept deliberately so a farm going down leaves the last weighing of both machines; `farm_first` is accurate for the weighing recorded, and the proposed switch to `current.record` would undo that design.
