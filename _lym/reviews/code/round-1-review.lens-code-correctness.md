```yaml
lens: code-correctness
outcome: reported
```

Task: run the `code-correctness` lens over the diff. All cases below were traced by reading; I ran no code.

**List: function or branch, case run, verdict**

`internal/configcli/presetadd.go`
- `presetForHub`:
  - No gate file: returns the row's preset unchanged. Correct.
  - New hub on the template (`scoper: none`, no tiers): nothing beside. Correct.
  - Gate config that does not load: refused before any write. Correct.
  - `joinedWithHub` error: nothing written. Correct.
- `languagesBeside`:
  - `go` hub with no tiers: gives `[go]`. Correct.
  - `none` hub with a tier: gives `[none]`. Correct.
  - `rust` hub with an unnamed `pytest` tier: gives nothing. **Wrong (F5).**
- `gateSettingsBeside`:
  - `gate.scoper` names another row: correct.
  - `gate.scoper` names the preset's own row beside another language: **wrong (F2).**
- `cutTierKey`: `tiers.tier0`, `tiers.tier0.dir`, `scoper`. Correct.
- `tierNumbersFor`:
  - No tiers gives 0, and highest tier 2 gives 4. Correct.
  - The language's only tier is `tier3`, or a hand-made one: **wrong (F1).**
- `gateKeysWith`:
  - Nothing added, a `marked` key, the live key: correct.
  - A key that lists only a tier covering the lowest one: **wrong (F3).**
- `takesList`, `joinedWithHub`, `listEntries`: null, empty text, scalar lens set, repeated entries. Correct. The template defaults of these keys are empty, so none is lost.

`internal/configcli/preset.go`
- `applyPreset`: the lens write fails after the gate write, then the preset is run again. It reuses the tier and adds none. Correct.
- The success message in a hub whose `gate.scoper` is the preset's row: **wrong (F2).**

`internal/gatecli/redfirst.go`
- `runRedFirst`: every row unjudgeable exits 5, no tiers is refused, config errors are refused. Correct.
- `runGoOverlayRedFirst`:
  - No module, a parse error, no tests: exit codes correct.
  - No-module way forward when the Go tier is neither tier0 nor tier1: **wrong (F7).**

`internal/gatecli/redfirstlanguage.go`
- Report constructors, `redFirstJudged`, `print`: red, green, no test, unjudged, refusal, signal. Correct.
- `redFirstLanguages`: one language, a miscounted tier, a key with no tier of a language. Correct.
- `mayHoldChangedTest`:
  - Empty diff, a test file, an inert file: correct.
  - A deleted file of an unjudged language: **wrong (F4).**
- `runLanguagesRedFirst`: no language left gives "no test", and an exit above 128 ends the call. Correct.
- `joinRedFirstReports`: none, one, and each precedence pair. Correct.

`internal/gatecli/redfirstcheckout.go`
- `run`: refusal texts and cancellation. Correct. The tier run reads `red_first_shared_build` through the tier's own row (`internal/gatecli/tiers.go:180`).
- `ensurePackages`:
  - No build declared: correct.
  - A further language's tier that inherits `gate.build`: **wrong (F6).**

`redfirstdotnet.go`, `redfirstpython.go`, `redfirsttypescript.go`: no tests, no fitting tier, an export failure. Correct; only the return type changed.

**Findings**

**F1. MEDIUM, `design`, `internal/configcli/presetadd.go`, `tierNumbersFor`**
- Summary: the preset overwrites whichever existing tier of the language has the lowest number, `tier3` included, and does not list it in any gate key.
- Case: a `go` hub with a hand-made `tier3: {scoper: python, ...}`, the shape `docs/languages.md:41-46` shows. `lym config preset python` gives `numbers=[3]`, `added=[]`.
- Result:
  - `tiers.tier3` is replaced whole by the ordinary pytest suite, and its `billed` and `manual` keys are lost.
  - `gateKeysWith` gets nothing to add, so no gate runs the Python tests. As `tier3` is billed by default, a run's agent may not run it either.
  - A hand-made slow or manual `tier1` of the language is lost the same way.
- Evidence: the `BilledTier` check covers only new numbers (`005-internal-configcli.diff:416-430`), and `added` alone reaches `gateKeysWith` (`:396`). `internal/gateslot/tiers.go`, `Tier.Billed`.

**F2. MEDIUM, `design`, `internal/configcli/presetadd.go`, `gateSettingsBeside` (the `ownsHub` branch)**
- Summary: running the preset of the row `gate.scoper` names, in a hub with other languages, changes settings the other languages share, while the envelope says they "are as they were".
- Case: a `python` hub with a `go` tier whose Go tests read `docs/`, so the operator took `docs/*` out of `gate.inert_paths`. `lym config preset python` is run again.
- Result:
  - `*.md` and `docs/*` are joined back in, so a docs change runs no Go tier. That is a false pass.
  - `gates.weave.scope` is also reset to `diff` for every language.
- Evidence: `005-internal-configcli.diff:385` keeps every setting when `ownsHub`. The message is at `:82`, and the help text "the inert paths included" at `:39-40`. `doc.go` admits the exception (`:14`), but the help and the message deny it.

**F3. MEDIUM, `design`, `internal/configcli/presetadd.go`, `gateKeysWith`**
- Summary: a gate key that runs the lowest tier through a covering tier never gets the new tier, and nothing says so.
- Case: `tier1` has `covers: [0]` and `finalize: {tiers: [1], scope: all}`, which is a valid config. The key does not contain 0, so it is skipped and landing never runs the added language's tests.
- Evidence: `005-internal-configcli.diff:445` tests only `slices.Contains(key.Tiers, lowest)`. `Tier.Covers` in `internal/gateslot/tiers.go` says a covering run executes the lower tier's tests. The envelope does not name the keys it left out.

**F4. MEDIUM, `design`, `internal/gatecli/redfirstlanguage.go`, `mayHoldChangedTest`**
- Summary: a deleted file counts as a changed test of an unjudged language, which turns a green or no-test result into a pass.
- Case: a `go` hub with a `rust` tier. A fix's Go tests are all green on the base, and the diff also deletes `old.rs`.
- Result: `IsCodeFile("old.rs")` makes Rust unjudged, so the call exits 5 instead of 3 and the bug gate passes. Deleting a Python test file under a key with no Python tier does the same.
- Evidence: `007-internal-gatecli-part2.diff:276-288` reads only the path. The judged TypeScript path already drops files the working tree lacks (`redfirsttypescript.go`, the `os.Stat` in `runTypeScript`).

**F5. LOW, `design`, `internal/configcli/presetadd.go`, `languagesBeside`**
- Summary: a tier that names no scoper but counts another language's tests is not seen as another language, though `tierNumbersFor` does see it.
- Case: a `rust` hub whose only further tier has counter `pytest` and no scoper, with `lens_set: [rust, python]`. `lym config preset rust` finds nothing beside, writes the plain preset, and replaces the lens set, the skills and `gate.refuse_raw`, dropping the Python entries.
- Evidence: `005-internal-configcli.diff:350-357` uses `LanguageOf`, while `:420` uses `TestedLanguage`.

**F6. LOW, `design`, `internal/gatecli/redfirstcheckout.go`, `ensurePackages`**
- Summary: a further language's tier with no build of its own runs the first language's `gate.build`, and the refusal then says to make `gate.build` create the packages.
- Case: a `go` hub with `gate.build` set, and a `python` tier with no `build` and no `.venv`. `BuildsOf` returns the Go build, which runs and makes no `.venv`. The refusal tells the reader to change the first language's build.
- Evidence: the new branch covers only `len(builds) == 0` (`006-internal-gatecli-part1.diff:500-508`). Its comment (`:493-494`) says the hub's build should stay the other languages'. `BuildOf` in `internal/gateslot/buildstep.go` falls back to `c.Build`.

**F7. LOW, `design`, `internal/gatecli/redfirst.go`, `runGoOverlayRedFirst`**
- Summary: the no-module refusal tells the reader to declare tier0 or tier1 at the module root, which is wrong when Go is a further language.
- Case: a `python` hub whose Go tier is `tier4` with a wrong `dir`. `goModuleOf` reads the lowest Go tier, `tier4`, so the fix is that tier's `dir`. Following the text would repoint `tier0`, the Python tier.
- Evidence: `006-internal-gatecli-part1.diff:170`; `internal/gatecli/gomodule.go:150-156`.

**Tool calls**
1. Searched `internal` for `checkoutRoot` and `RedFirstSharedBuild`, and read `internal/gatecli/worktreebuild.go`. My context lacked whether a tier run reads the shared-build fact from the hub's row or the tier's, and how a cancelled build ends.
2. Read the `languageconfig` and `lenses` templates, `Layers`/`readLayers` in `configengine`, and this hub's `gate.yaml`. My context lacked the list keys' template defaults, which layers `TopLevelValue` reads, and a real set of gate keys to test `gateKeysWith` against.

I created no throwaway repository.
