```yaml
lens: code-scope
outcome: reported
```

I traced the diff's changes against the board entry's goal points (the record holds no `Added after Discussion` entries); I found no scope findings.

**Per change:**
- **C1, the tag rule.** `internal/yamlengine/set.go:300-319`: `scalarSetTag` keeps the leaf tag only when `decodesUnderTag` accepts the value, and otherwise resolves the tag from the value's own text. This builds G1's purpose, that `--set autonomy=unattended` lands, by fixing the cause the summary names. It changes the behaviour for every module's bool and numeric keys, not just beam's. That is forced by fixing the defect where it starts (the `Root-Cause:` trailer on 1789cdadc), not separate scope.
- **C2, doc comments.** `SetValues` (`set.go:112-114`), `SetSparse` (`layers.go:171-173`) and `scalarSetTag` (`set.go:294-299`) are reworded. Forced by C1.
- **C3, the `TestSetSparse` row.** It adds a `squash: false` leaf to `sparseTemplate` and a row writing `squash: unattended` (`layers_test.go:26`, `:42`, doc line `:33`). Forced by C1, as its test.
- **C4, the `TestDispatchSet` change.** It adds a `module` field, a `wantValues` read-back, and a beam `autonomy=unattended` row (`configcli_test.go:18-84`). Builds G2.
- **C5, commit 62edd716.** "seed the beam autonomy set case and rewrap the tag comments" is a follow-up to C2 and C4. Forced.

**Per decision:**
- **G1** asks to find the beam config struct that decodes `autonomy` as bool and give it the level type `dobbyengine` uses. C1 builds it, with C2 and C5 alongside. The literal mechanism the entry guesses at has no target. `dobbyengine.Config` (`internal/dobbyengine/config.go:100-116`) has no autonomy field, and no non-test Go struct carries a `yaml:"autonomy"` tag. The loader that refused the value reads the key through `map[string]any` and `checkTaskSetting` (`config.go:191-194`, `:222-230`), which already accepts `unattended`. The refusal came from the explicit `!!bool` tag the write put on the value (`set.go:79` at the base). So the diff makes the change the entry asks for, at the place the fault is. This is no unrecorded parent correction, because the entry's Idea rests on a guess ("some loader ... still types `autonomy` as a bool") that the code contradicts. The change description states that the premise is false (`summary.md:5-7`).
- **G2** asks for a test that `lym config beam --set autonomy=unattended` lands and reads back. C4 builds it: the row asserts the success envelope, which runs after the beam loader's write check, then decodes the written `beam.yaml` and finds `autonomy` = `"unattended"` (`configcli_test.go:38-46`, `:70-84`). Whether reading the file back is enough, or the value should be read through `LookupAutonomy`, is a depth question for the code-tests lens, not a scope gap.

Findings: none.

Tool calls:
1. `grep` for `type Config struct` in `internal/dobbyengine/config.go`, and for `yaml:"autonomy` across `internal`. The manifest had not shown the beam `Config` struct's fields, which I needed to settle whether G1's literal target exists.
