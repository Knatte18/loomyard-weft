```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff that changes `tapestry.plan.lenses` from guard to `CategoryNone`.

**Functions and branches, with the case I ran for each**

- `TapestryConfigSpec` (`tapestry.go:167`), local file `plan: {lenses: ""}`: `LocalDenied` no longer holds `plan.lenses`, so `configengine.Layers` accepts it. Correct.
- `TapestryConfigSpec`, local file `plan: {reviewer_fan: ""}` or `plan: {auto_accept: true}`: both are still guard, so both are refused. Correct.
- `LoadTapestryConfig`, local `lenses: ""`: `cfg.Plan.Lenses == ""`. `PlanTable` (`plan.go:130`) sets `forks=false`, adds no directive and sets no `ForkSubagents`. Correct.
- `planLensesSet` (`entries_planwrite.go:105`), resolved value `""`: returns false, so `fixer.Forked` is false and the plan gate needs no lens review. Correct.
- `LoadTapestryConfig`, local `lenses: no-such-fan`: the load passes, because `ValidateFanKeys` (`tapestry.go:265`) covers only `reviewer_fan`, `fixer_fan` and `assist_reviewer_fan`. `PlanTable` → `planLensDirective` → `twillLenses` refuses it, naming `tapestry.plan.lenses` (`twill.go:58`). The value is refused, but late; see finding 1.
- `planLensesSet`, local `lenses: 5` or `lenses: null`: `SettingLookup` returns the raw decoded value (`settinglookup.go:84`), which is int 5 or nil. It is refused, but the way forward names the wrong file; see finding 2.
- The `config.go:658` comment is comment-only; no code ran.

**Findings**

1. LOW, design, `internal/loomengine/tapestry.go:265`. When the local layer names an unknown fan, `lym config tapestry --layer local --set` and the profile/`run_settings` seed both accept it. It is refused only when Plan-Write spawns, after Discussion has run.
   - `loom.code.reviewer_fan`, which the decision record names as the model, is resolved at load by `LoadConfig` → `ValidateFanKeys` (`config.go:929`), and at profile lay by `checkLaidCodeFans` (`codeprofile.go:145`).
   - `LoadTapestryConfig` does not resolve `plan.lenses` through `lenses.yaml`, so `CheckLoad` (`configcli.go:298`) cannot catch it.
   - Fix: when `cfg.Plan.Lenses` is non-empty, resolve it in `LoadTapestryConfig`.
2. LOW, design, `internal/shedrecipe/entries_planwrite.go:112`. When `tapestry.plan.lenses` resolves to a non-string, such as `5` or `null` from a profile's local layer, the refusal says "set tapestry.plan.lenses in tapestry.yaml".
   - Now that the key is open, the bad value can sit in the pair's local layer, which overrides `tapestry.yaml`.
   - Following that advice does not clear the error.
   - Fix: name the run profile or the task's `run_settings` (the local layer) as a source too.

Tool calls:
- 1: grep of `configreg/settinglookup.go` and the `Setting` wiring, to learn whether `env.Setting` returns raw or typed values for a non-string `plan.lenses`. The manifest did not cover it.

I created no throwaway repositories.
