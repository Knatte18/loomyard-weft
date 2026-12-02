---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go#moveLine
    summary: A farm-pinned run that moves back to a returned farm prints an expected-finish gain as its reason, though the pin moved it and the farm's finish may be the longer one.
    fix: "In internal/gatecli/farmchoice.go, give moveLine a pinned bool parameter and pass e.placeOn == beamsetting.GateHostFarm from its one call in placeTier. When pinned is true and choice.Machine is gateslot.MachineFarm, return \"gate test: %s moves its wait from this machine back to the farm %s, which is up again, since the call's host is farm\" with tierName(run.number) and farmMachine, before the finish-comparing branch. Leave the farmUp-false line and every other line unchanged: the one test asserting a move line, internal/gatecli/farmrun_integration_linux_test.go:587, asserts the farm-to-this-machine line, which this does not touch."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/doc.go:72
    summary: The package doc's Machine choice section still says the run always waits on the earlier finish, and says nothing of Placement.Pinned.
    fix: "In internal/gateslot/doc.go's `# Machine choice` section, after the sentence ending \"earlier by at least a tenth.\", add: \"A run pinned to a machine waits there whatever the finishes, save a run pinned to the farm while no farm is a candidate, which waits locally.\""
---

The diff makes the change the board entry's Design asks for.
`beam.gate_host` is a per-task beam setting read through `dobbyengine`'s one lookup up the board's project chain, with the template's `auto` as the default.
`--host` replaces it for one call, is validated on both the detached and `--wait` paths, and travels in the detached runner's call key.
`local` keeps every tier off the farm and skips the listener start.
`farm` pins the wait through `gateslot.Placement.Pinned` and falls back to this machine when the farm is no candidate.
`auto` leaves today's expected-finish choice untouched.
A setting that does not read prints its cause with a way forward and places as `auto`, so it never fails the gate.

### [LOW] A pinned move back to the farm misstates its reason

**Location:** `internal/gatecli/farmchoice.go#moveLine`

**Issue:** Under `--host farm` or `beam.gate_host: farm`, a run whose farm went down waits locally.
When the farm comes back, `ChooseMachine` returns the farm because of the pin, and `placeTier` prints `moveLine`.
`moveLine` always explains a move as the target being expected to finish sooner, quoting "in <FarmFinish> instead of <LocalFinish>".
Under the pin the farm's finish may be the larger figure, so the line gives a false reason for the move.

### [LOW] gateslot's package doc omits the pin

**Location:** `internal/gateslot/doc.go:72`

**Issue:** The `# Machine choice` section says a run waits on the earlier finish and moves only on a tenth's gain.
`ChooseMachine` now overrides that for a pinned run, as its own doc says, and the package doc is left describing the old rule alone.

## Rejected

- code-scope's LOW `decision` on the key being `gate_host` rather than the Design's `host`: the Design fixes the values, the inheritance and the `--host` flag, which all land as asked. The key has to live in a module's namespace, and `beam.host` would not say what it places. The change description states the naming openly, and no reading of the entry is contradicted.
- code-tests' NIT on the `TestFarmRoute` row "a call whose host is farm goes": the row is not redundant. An implementation that routed only an empty or `auto` host to the farm would pass every other row and fail this one.
