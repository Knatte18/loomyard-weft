```yaml
lens: code-scope
outcome: reported
```

Task: trace the committed diff to the goal points of the board entry (lens code-scope).

**Decisions** (the decision record alone is the answer key; it has no `Added after Discussion` entries)
- G1: red-first runs once per language of the changed tests.
- G2: a preset adds a language as new tiers with their own `scoper` and `build`, and leaves the first language's settings as they are.
- G3: `docs/languages.md` says how to set up such a hub, in separate folders and mixed in one.
- G4 (operator): any combination of languages, more than two included, whichever `gate.scoper` names. The choosing code names no language, and a test over every row covers a new row with no edit.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| `redfirstlanguage.go` and the split and join in `redfirst.go` | G1, G4 (see finding 1) |
| Runners return `redFirstReport` instead of printing (go, dotnet, python, typescript, checkout) | forced by G1 |
| `goModuleOf` moved into the go run, with the `--base HEAD` to `base` test row edit | forced by G1 |
| `ensurePackages` names a tier's own build in a hub of several languages | G1 |
| `presetadd.go`, `preset.go`, its help and envelope, configcli `doc.go` | G2, G4 (see finding 2) |
| `checkRedFirstBeside`, `changedTestOf`, `checkPresetsBeside` | G4 (see finding 3) |
| `TestJoinRedFirstReports_…`, new `TestGateRedFirst` subtest | G1 |
| New setup section in `docs/languages.md` | G3 |
| Red-first and preset lines in `docs/overview.md`, the three hub docs, the darn recipe and fragment, `gateslot`, `loomshed`, `shedrecipe` docs, `template.yaml` | forced by G1 and G2 |
| `pattern/PATTERN-language-table.md`, research preamble and index | forced by G1 and G2 |

No change lacks a decision.

**Decisions and what builds them**
- G1: built, but goes further than asked (finding 1).
- G2: built, with a gap when `gate.scoper` names the preset's language (finding 2).
- G3: built, both layouts covered.
- G4: the production code names no language. The proof has hard-coded assumptions about rows (finding 3).

**Findings**

1. **MEDIUM, scope**: `internal/gatecli/redfirstlanguage.go:211`, with `mayHoldChangedTest` at 156-161
   - Summary: the diff loosens the check for a language it can judge, which the entry does not ask for.
   - `joinRedFirstReports` ranks unjudged (exit 5, which the gate passes) over green (3) and no test (4).
   - In a Go hub with a `none` tier, changing `go.mod` is enough for the `none` row to count. In a hub with a `rust` tier, any changed `.rs` file is.
   - A Go fix whose tests are all green on the base, or that has no test at all, then passes. Before the diff it exited 3 or 4 and was held.
   - The entry asks that a second language's tests be judged, not that they excuse the first language's.
   - Evidence: `redfirstlanguage.go:211`; `internal/loomshed/redfirstrules.go:116`; `_lym/landing/summary.md`, "Design decisions", which states the effect as the writer's own choice.

2. **MEDIUM, scope**: `internal/configcli/presetadd.go:98` and `:117`
   - Summary: "leaves the other language's settings as they are" does not hold when `gate.scoper` names the preset's own row.
   - With `ownsHub` true, every preset setting is kept. `gate.inert_paths` gains `*.md` and `docs/*`, `gates.weave.scope` becomes `diff`, and `gate.build` is rewritten. All of these also act on the other languages' tiers.
   - Example: a hub set by hand with `scoper: python` and a `go` tier, then `lym config preset python`. A Go test that reads a `.md` file then stops running on a change to it.
   - G4 requires the behaviour whichever row `gate.scoper` names. The envelope still says "the settings of go are as they were" (`internal/configcli/preset.go`, the `beside` branch of `applyPreset`).
   - `internal/configcli/doc.go` states the exception, but the verb's help and `docs/languages.md` do not.
   - The test misses it: its re-run loop compares only tiers and their count for the hub's own row (`preset_test.go`, end of `checkPresetsBeside`).

3. **LOW, scope**: `internal/configcli/preset_test.go:280` and `:298`; `internal/gatecli/scopekind_test.go`, `changedTestOf`
   - Summary: some valid new rows would need a test edit, against G4's "covered with no edit".
   - `checkPresetsBeside` expects one tier per preset (`BilledTier + 1 + i`) and a `lens_set` equal to the row's name.
   - `changedTestOf` gives every row without a source extension the same path, so a second such row makes both match and fails the "that row's alone" check.
   - The preset test also never reads `shuttle.deny_python` or the rename lists, so the proof does not cover every setting a preset writes.

Tool calls: none. No throwaway repository was created.
