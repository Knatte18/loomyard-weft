```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the board entry's Goal points and report anything that is out of scope or left unbuilt.

**Decisions.** The record holds the Goal only and has no `Added after Discussion` entries.
- **G1:** one setting, `host: auto | local | farm`. It is inherited task, then project, then P0, with `auto` as the hub default. No value means inherit, and there is no per-gate key.
- **G2:** a `--host` flag on `lym gate test` overrides the setting for one call.
- **G3:** `auto` is today's choice in `farmchoice.go`, the machine expected to finish first.
- **G4:** `local` never asks the farm.
- **G5:** `farm` waits for a farm slot, and runs on this machine when no farm is connected.

**Per change:**
- **C1:** `beamsetting.GateHostKey`, the `GateHost*` values, `GateHostValues` and the `TaskKeys` entry (`internal/beamsetting/beamsetting.go`). Traces to G1.
- **C2:** dobbyengine `GateHostKey`, its `ConfigSpec` category, the `checkTaskSetting` case, `LookupGateHost`, and the template's `gate_host: "auto"`. Traces to G1: inheritance up the chain, template default `auto`, and absence inherits through `lookupWithPlace`. No per-gate key was added, so G1's last clause holds.
- **C3:** `TestLoadConfig` rows in `config_test.go`. Forced by C2 as its tests.
- **C4:** `boardcli/cli.go` upsert help, `dobbyengine/doc.go`, the `beamsetting` package doc and `pattern/PATTERN-config-layers.md`. Forced by C1/C2, since each document lists the per-task keys.
- **C5:** the `--host` flag and help in `cli.go`, `testRequest.host`, `words()` in `detachfront.go` and the `flagShapeRefusal` check in `run.go`. Traces to G2; the call-key line is forced so the detached runner keeps the flag.
- **C6:** `gateHost`, `lookupGateHost` and `gateHostKeyName` in `farmroute.go`, plus `execution.placeOn` and its assignment in `run.go`. Traces to G1 (reading the setting at call time) and G2 (the flag wins).
- **C7:** `run.go` skips `ensureFarmListener` for `local`, and `farmRoute` excludes `local`. Traces to G4.
- **C8:** `gateslot.Placement.Pinned`, the pinned override in `ChooseMachine` and the pin set in `weighMachines`. Traces to G5. The local fallback comes from the existing `Farm == nil` early return.
- **C9:** the `farmchoice.go` file header and the `weighMachines` doc, the `farmRoute` doc and the `ChooseMachine` doc. Forced by C7/C8.
- **C10:** the `TestFarmRoute` rows and the `TestChooseMachine` rows. Forced by C7/C8 as their tests.
- **C11:** commits 204afe3 and 2abf87b re-break comment lines. Their net effect is on lines the diff already adds (C1–C9), so they are forced by those changes, not separate scope.

**Per decision:**
- G1: C1, C2, C6 (docs C4, tests C3)
- G2: C5, C6
- G3: no code change, as intended: with `placeOn` set to `auto`, `Pinned` stays `MachineNone`, `farmRoute` is unchanged and `pickMachine` decides as before (`chooser.go` `ChooseMachine`; `farmchoice.go:199`).
- G4: C7 (test row in C10)
- G5: C8 (test rows in C10)

No change traces to no decision. No decision is left unbuilt.

**Findings:**
1. **LOW, class `decision`,** at `internal/beamsetting/beamsetting.go:19` (`GateHostKey = "gate_host"`) and `internal/dobbyengine/template.yaml:13`. The Design names the setting `host` (`host: auto | local | farm`), but the diff ships it as `beam.gate_host`. No `Added after Discussion` entry records the rename, and the summary presents it as a writer's design decision ("The setting lives in `beam.yaml` as `beam.gate_host`"), not as a parent correction. The rename is defensible inside the `beam` module, where a bare `host` key is ambiguous, but it departs from the entry's literal key name with no record. Evidence: decision record `## Goal`, Design bullet 1; `_lym/landing/summary.md`, "Design decisions" bullet 1. Fix: none to the code; the parent rules whether `gate_host` stands for `host`.

Tool calls: none. Throwaway repositories created: none.
