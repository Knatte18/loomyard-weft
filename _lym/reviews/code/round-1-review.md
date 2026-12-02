---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomengine/tapestry.go#LoadTapestryConfig
    summary: "An undefined fan in tapestry.plan.lenses passes the load and CheckLoad, so a profile, run_settings or local --set with a typo is refused only when Plan-Write spawns, after Discussion; loom.code.reviewer_fan, the model the record names, is resolved at load"
    fix: "In LoadTapestryConfig (internal/loomengine/tapestry.go), add one entry to the lenses.ValidateFanKeys list after the assist_reviewer_fan entry: {Key: planLensesKey, Fans: lenses.FanList{cfg.Plan.Lenses}}. planLensesKey is the unexported constant in internal/loomengine/keys.go of the same package. ValidateFanKeys skips an empty entry, so \"\" still loads and turns the forks off, and a non-empty name is resolved through lenses.yaml with a refusal naming tapestry.plan.lenses. The twillLenses refusal at Plan-Write stays as is. Unverified: whether any existing tapestry load test fixture sets plan.lenses to a fan its lenses.yaml lacks and would now fail at load."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shedrecipe/entries_planwrite.go#planLensesSet
    summary: "The non-string refusal tells the operator to set tapestry.plan.lenses in tapestry.yaml, but with the key now open the bad value can come from the pair's local layer, which overrides tapestry.yaml, so following the way forward does not clear the error"
    fix: "In planLensesSet (internal/shedrecipe/entries_planwrite.go), change the way forward of the non-string refusal to name both sources, for example: way forward: set tapestry.plan.lenses to a fan name or an empty string in tapestry.yaml, or in the run profile or the task's run_settings that writes the pair's local tapestry layer. Keep the rest of the message."
---

### [LOW] An undefined plan writer fan is refused only at Plan-Write

**Location:** `internal/loomengine/tapestry.go#LoadTapestryConfig`

**Issue:** The record opens `tapestry.plan.lenses` "as `loom.code.reviewer_fan` is", with a value that names only a fan `lenses.yaml` defines.
`loom.code.reviewer_fan` is resolved at load through `lenses.ValidateFanKeys` (`internal/loomengine/config.go:929`).
`LoadTapestryConfig`'s `ValidateFanKeys` list (`internal/loomengine/tapestry.go:265-271`) holds only `reviewer_fan`, `fixer_fan` and `assist_reviewer_fan`.
An unknown fan set in the local layer passes the load and `configreg`'s `CheckLoad`.
`twillLenses` (`internal/loomengine/twill.go:52-58`) refuses it, naming the key, only when Plan-Write builds its table, after Discussion has run.
The change description chose this route on purpose.
The value rule holds, so this is LOW: the refusal comes late, not never.
The code-scope lens raised the same gap as a `scope` finding; it is merged here.

### [LOW] The non-string refusal's way forward names only tapestry.yaml

**Location:** `internal/shedrecipe/entries_planwrite.go#planLensesSet`

**Issue:** `SettingLookup` returns the value as yaml.v3 decodes it (`internal/configreg/settinglookup.go:60-86`).
So a local-layer `lenses: 5` reaches `planLensesSet` as an int, and the refusal at `entries_planwrite.go:112` says "set tapestry.plan.lenses in tapestry.yaml".
Before this diff the key could not sit in the local layer.
Now a run profile or `run_settings` can put it there, above `tapestry.yaml`, and the way forward that message gives no longer clears the error.

## Rejected

- code-scope F1 (an undefined fan is checked only at Plan-Write): the same defect as F1. It is merged there and kept as `design`, because the value rule holds at Plan-Write and only the timing of its refusal differs from the named model.

## Focus checks

- Stale guard claims: the `TapestryConfigSpec` and `ConfigSpec` comments, `PATTERN-config-layers.md` and `docs/overview.md` now say the key is open. `loom.discussion.lenses` stays `guard` (`config.go:720`), and the prose still calls it closed (`docs/overview.md:1601`, `PATTERN-config-layers.md`).
  No other comment, template line, stencil or spec still claims `tapestry.plan.lenses` is closed.
- Only `plan.lenses` changed category. `plan.reviewer_fan`, `plan.fixer_fan` and `plan.auto_accept` stay barred, and `TestModules_EveryTemplateKeyClassified` pins all three.
- Value handling: `""` gives `forks=false` in `PlanTable` and `planLensesSet == false`, so the run gets no fork authorization and no lens-review gate. An undefined fan is refused at Plan-Write (see F1).
- `docs/overview.md`: the two added lines match the code, and the key list and guard sentences around them still agree.
- The `configreg_test.go` changes move the key from denied to accepted and widen nothing else. Each test still checks what its name says.
- No file in the range touches profile `lean` or `profiles.yaml`.
- The commit message, `PATTERN-config-layers.md`, `docs/overview.md` and the Go comments name no tooling beyond the repository's own subjects.
- Merge danger: a `two-way` door with a `tapestry` blast radius fits. The diff changes no record format, no setting's meaning and pushes nothing.
