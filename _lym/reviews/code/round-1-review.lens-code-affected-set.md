```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: each change the diff makes, what it affects outside the touched lines, and whether the diff covers it.

**Per change, the affected set:**

1. **`beamsetting.GateHostKey` added to `TaskKeys()`**
   - `dobbyengine.TaskSettingKeys()` (tasksetting.go:76) passes the list through: covered.
   - `configreg`'s beam module `DefaultDenied` takes `dobbyengine.TaskSettingKeys()` (configreg.go:154). The hub default file is refused automatically, and so is `hubreconcile`'s per-task move step: covered.
   - Plain-project `run_settings` admission in `boardengine/task.go:428` derives from `TaskKeys()`: covered.
   - No test pins the `TaskKeys` list (searched `*_test.go`).
   - `beamsetting`'s package doc lists the key (beamsetting.go:3): covered.
2. **`gate_host` in `template.yaml`, `ConfigSpec` and `checkTaskSetting`**
   - `ConfigSpec().Categories` classifies it `CategoryNone`, so the every-template-key-classified test is satisfied: covered.
   - The `checkTaskSetting` doc (config.go:184) is updated: covered.
   - `TestLoadConfig` has rows for it: covered.
3. **`dobbyengine.LookupGateHost`**
   - Its one caller is `gatecli.lookupGateHost` (farmroute.go).
   - `dobbyengine/doc.go:325-328` lists it: covered.
   - The `PATTERN-config-layers.md` per-task rule lists `beam.gate_host`: covered.
   - The `boardcli` upsert help (cli.go:749) is updated: covered.
4. **Board files' per-beam setting columns (`hubgeom.BeamModes`)**
   - They don't show the key, but they already left out `land_notice`, `run_watch` and `plan_ahead`. This follows existing practice, so it's no finding.
5. **`lym gate test --host` flag, its `testRequest.host` field, `words()` and `flagShapeRefusal`**
   - The call key in detachfront.go carries `--host`: covered.
   - The refusal runs in both the detached front (detachfront.go:261) and `runTest` (run.go:47): covered.
   - The help text and `gatecli/doc.go:462-465` describe it: covered.
   - Every user-facing message renders the key name through `configengine.KeyName` via `gateHostKeyName()`, as `PATTERN-config-key-names` requires: covered.
6. **`gateslot.Placement.Pinned` and the new `ChooseMachine` behaviour**
   - Its one producer is `weighMachines` (farmchoice.go:199).
   - `ChooseMachine`'s own doc is updated: covered.
   - The "Machine choice" section of `internal/gateslot/doc.go` (lines 72-80) is not updated. It still says `ChooseMachine` "picks the machine a tier run waits on" by expected finish, and has nothing on the pin: **not covered**.
   - The `farmchoice.go` header is updated: covered.
7. **`farmRoute` and `ensureFarmListener` gated on `placeOn`**
   - `gatecli/doc.go`'s farm section is updated.
   - `farmchoice_test.go` builds `execution` with no `placeOn`, which reads as auto, so existing behaviour holds: covered.
8. **Commit messages, departures and declared PATTERN changes**
   - The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
   - The directive declares no PATTERN changes, so nothing is owed.
   - `PATTERN-config-layers.md`'s list is extended consistently.
   - No stencil is changed.

**Findings:**

- **LOW · consistency · `internal/gateslot/doc.go:72-80`**
  - Summary: the package doc's "Machine choice" section still says `ChooseMachine` always picks the machine with the earlier expected finish. It doesn't mention the new `Placement.Pinned`, which keeps a farm-pinned run on the farm whatever the finishes and sends it local when no farm is a candidate.
  - Evidence: `internal/gateslot/doc.go:74` against the new `internal/gateslot/chooser.go` doc lines and `if p.Pinned != MachineNone` in `ChooseMachine`.
  - Fix: add one or two sentences on `Pinned` to that section.

I created no throwaway repositories.

Tool calls:
1. Grepped every file naming `beam.plan_ahead`, plus the `DefaultDenied` wiring, to find per-task-setting consumers and docs outside the manifest.
2. Grepped `starts.go`, `dobbyreads.go`, `tasksetting_test.go` and the `TaskKeys` test usages, to check for tests or readers that pin the per-task key list.
3. Grepped docs, stencils and patterns that describe farm placement and gate flags, plus `PATTERN-gate-farm.md`, to find rule documents describing the changed behaviour.
4. Read the "Machine choice" section of `internal/gateslot/doc.go` and searched `farmchoice_test.go` (no match), to check whether the package doc describes `ChooseMachine` without the pin.
