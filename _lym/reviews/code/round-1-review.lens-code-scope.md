```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions** (the record has no `Added after Discussion` entries):
- **G1.** Open `tapestry.plan.lenses` to the local layer, as `loom.code.reviewer_fan` is. Its value names only a fan the guarded `lenses.yaml` defines, or `""` for no forks.
- **G2.** Update the comments in `tapestry.go` and `config.go` that say no local override can turn the lens forks off.
- **G3.** `loom.discussion.lenses` stays guard.
- **G4.** Profile `lean` keeps the plan writer's forks.
- **G5.** The key is opened for benching and other profiles, never to change `lean`.

**Changes, each with its decision:**
- **C1.** `internal/loomengine/tapestry.go:167`, `"plan.lenses": guard` becomes `none`: traces to G1.
- **C2.** `internal/loomengine/tapestry.go:149-154`, the `TapestryConfigSpec` doc comment: traces to G2.
- **C3.** `internal/loomengine/config.go:658`, the comment now names Discussion-Write's forks: traces to G2 and G3.
- **C4.** `internal/configreg/configreg_test.go:254,408`, the denied-keys table and the local-layer row: forced by C1.
- **C5.** `pattern/PATTERN-config-layers.md:28-30`, the rule document's Guard paragraph names the key open: forced by C1.
- **C6.** `docs/overview.md:1690-1691`, the doc names the empty value and the open key: forced by C1, since the doc describes the key's layering.

**Decisions, each with the changes that build it:**
- **G1:** C1, with C4, C5 and C6 forced by it. The "names only a fan the guarded `lenses.yaml` defines" part is built only at Plan-Write; see F1.
- **G2:** C2, C3.
- **G3:** C3; `"discussion.lenses": guard` stays at `config.go:720`.
- **G4:** no file in the range touches a profile or `profiles.yaml`, so it holds by absence.
- **G5:** same as G4.

**Findings:**

- **F1. LOW, class `scope`.** Location: `internal/loomengine/tapestry.go:265-271`.
  G1 asks for the key to be opened "as `loom.code.reviewer_fan` is". That key's value is checked against `lenses.yaml` when the config loads, through `lenses.ValidateFanKeys` (`internal/loomengine/config.go:929`, `fanKeys` at `config.go:840`). The diff adds no such check for `tapestry.plan.lenses`: the `ValidateFanKeys` list in `LoadTapestryConfig` (`tapestry.go:265-271`) still holds only `reviewer_fan`, `fixer_fan` and `assist_reviewer_fan`.
  So a fan name that `lenses.yaml` does not define, set by a profile, `run_settings` or `lym config --layer local`, passes the load and `configreg`'s `CheckLoad`. It is refused only at Plan-Write, through `twillLenses` (`internal/loomengine/twill.go:52-58`). The change description chose this on purpose ("the loader adds no check of its own").
  Fix: if parity with `loom.code.reviewer_fan` is wanted, check a non-empty `Plan.Lenses` through `lenses.ResolveFan` in `LoadTapestryConfig`, naming the key.

No other unrequested scope and no unbuilt decision.

Tool calls: none. Throwaway repositories created: none.
