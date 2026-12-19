```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Cases run:**

- **`LoadLaunchGuards`, full load succeeds** (`scoper: go`, `refuse_raw: ["go test"]`): returns the list and the go row. Correct.
- **`LoadLaunchGuards`, absent hub file:** `ErrConfigAbsent` gives the zero row, so no foreign-script row is added. Correct, as documented.
- **`LoadLaunchGuards`, stack does not merge:** returns `loadErr`, as `LoadRefuseRaw` did. Correct.
- **`LoadLaunchGuards`, an unrelated key fails** (a scopeless `gates:` entry): reads the list and `scoper: go` from the merged stack and returns the go row. Correct; the codex `ScopelessGateKeyStillLaunches` row asserts that language.
- **`LoadLaunchGuards`, scoper of the wrong YAML type** (`scoper: [go]`): `yaml.Unmarshal` into the struct whose `Scoper` field is a `string` fails, so the function returns `loadErr` and the launch is refused. The base launched with a warning, because its struct decoded only `refuse_raw`. **Not correct** (finding 1).
- **`LoadLaunchGuards`, scoper string naming no row** (`scoper: cobol`): the full load fails, the fallback lookup misses, and the zero row means no foreign-script row, with only the generic warning logged. Matches the doc comment. Correct as specified.
- **`LoadLaunchGuards`, invalid `refuse_raw` in the fallback:** returns the list's error with the gate config's way forward. Correct, same as the base.
- **`foreignScriptInterpreters`:**
  - In a go hub: python, python3, node, nodejs, perl, ruby, php.
  - In a python hub: node, nodejs, perl, ruby, php.
  - In a none hub: the same list as in a go hub.
  - Correct over the shipped table. A latent gap remains (finding 2).
- **`foreignScriptRow`:** the list always holds at least the three fixed names, so `interpreters[:last]` cannot panic. The steer reads "a python, python3, node, nodejs, perl, ruby or php run is refused…", and the notice is the steer plus a period. Correct.
- **`foreignScriptPattern`:**
  - Denied: `python3 x`, `python3.12 x`, `nodejs a.js`, `/usr/bin/ruby`. With the `python` alternative tried first, `python3` still matches after backtracking, because `3` fails `wordEndPattern`.
  - Allowed: `php-cgi`, `nodemon`, `perl5.36`. Each fails the word end on `-`, `m` or `5`.
  - Correct against the doc comment.
- **`Rows` with the zero row:** no foreign-script row. With a named row, it is added after `rowsAfterRawGo` and before `readOnlyRows`. Correct; consumers key rows by name, and the claude Prepare test count moved from 13 to 14.
- **`init` in `shellguard`:** `checkTexts` runs over each shipped language's row, and `langtable` initialises first because `shellguard` imports it. Correct.
- **`parseRow` interpreter check:** `""` is refused, `ex+` is refused, `python3` and `nodejs` pass. Correct.
- **claudeengine `Prepare`:** fills `cfg.Language` on the local copy before `buildSettings`, `buildDenyNotice` and the launch manifest, by the same path `RefuseRaw` already takes. The interactive flag gates installing and announcing through `SwitchDenyForeignScripts`. Correct.
- **claudeengine `init`:** `Rows()[0]` is the go row, so the new switch is checked in both maps. Correct.
- **codexengine `Prepare`:** `guardIn` takes `spec.Interactive` and the language; `installedGuards`, `denyNotice` and `launchFacts` all carry the language. Correct.
- **envkit `walkNil` / `collectSeamStructs` with `WebsterDeps.ShuttleCfg.Language`:**
  - The engine fills the field on its own copy, so it is always the zero row in an Env.
  - Skipping it hides no wiring.
  - Correct.

**Findings**

1. MEDIUM, design — `internal/gateslot/launchguards.go:45-51`.
   - A `gate.scoper` value of the wrong YAML type, such as `scoper: [go]`, now makes the fallback's `yaml.Unmarshal` fail. The function then returns `loadErr`, so every session launch is refused, the orch's included.
   - At the base, `LoadRefuseRaw` decoded only `refuse_raw`, so the same config launched with a warning.
   - The fallback no longer keeps the guarantee its own doc comment states: a launch runs no gate, so a key it does not read never refuses it. The orch launch is one of those refused.
   - Evidence: the diff's `launchguards.go` struct `{RefuseRaw []string; Scoper string}` and its early return on the unmarshal error; the removed struct in `LoadRefuseRaw` in `config.go` held only `RefuseRaw`.
   - Fix: decode `scoper` so that a mistyped value gives the zero row instead of an error, for example as a `yaml.Node` or `any` taken only when it is a string.

2. LOW, design — `internal/langtable/langtable.go:775-779` and `internal/shellguard/foreignscript.go:25-33`.
   - `Parse` refuses a source extension two rows share, but not a script interpreter two rows share.
   - If two rows named the same interpreter, `foreignScriptInterpreters` would still refuse it to a hub of either row, because the other row adds it.
   - That contradicts `docs/languages.md`, which says the guard refuses "every row's interpreters but its own hub's row's".
   - Latent only: the shipped rows share none today.

Tool calls: none. Every case above was run from the inherited context. I created no throwaway repository.
