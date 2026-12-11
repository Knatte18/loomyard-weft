```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I list what reads or describes it and say whether the diff leaves it right.

**Per change: the affected set, and whether it is covered**

1. **Pane-line and argv shape (`<lym> tenter run`)**
   - `tenting.LineWithEnv` and `runArgs` → `Line`, `Argv`, `Unwrap`, `RevivalWrap`: covered.
   - Tests: `tenting_test`, `shuttleengine/tenter_test`, `accountrelaunch_test`, `tentingrestart_test`, `cardverify/runner_test`: covered.
   - Stub scripts in hardencli, gatecli, tierrun, renamecheck_run and driftengine skip to `--` and ignore the verb, so they need no change.
2. **`notEnforcedPrefix` becomes `lym tenter: not enforced: `**
   - tenter's `printLine` writes `at.name` = `root.CommandPath()` = `lym tenter`: `cli/command.go:334`, `:347`, `:515`.
   - `TestCheckOf` rows updated: covered.
3. **`ApproveLine` becomes `lym tenter approve`**
   - Callers that pick it up: `beamcli/dobbyprime.go:44-45`, `shuttleengine/tenter.go:121`, `:264`: covered.
   - `accountrelaunch_test.go:524` asserts the substring `tenter approve`, which still matches: covered.
   - `shuttleengine/template.yaml:15` still says `tenter approve`: **not covered** (F1).
4. **`Look` (running lym binary, or a PATH `tenter` stand-in under go test) and the `Absence` text**
   - Callers: `claudecli/machine.go:336-338`, `shuttleengine/tenter.go:138` (seam `look`), `:86`, `:178`, `:234`.
   - The way-forward test row `SwitchOnWithNoTenterRunsNothing` is updated: covered.
   - The package docs of shuttleengine (lines 64-84) and claudecli are updated, as is docs/overview.md at lines 769 and 1190: covered.
   - Missed: `shuttleengine/doc.go:101`, `docs/overview.md:779` and `template.yaml:15` (F1, F2).
   - Fixtures that make up their own error text ("no tenter is on PATH", "install tenter") in `driftengine/compare_test.go:74`, `capture_test.go:749`, `languageconfig/renamecheck_run_test.go:38`, `:64` and `websterengine/beginbatch_test.go:75`, `:81` drive no production text. They are left stale (F3).
5. **`main` dispatch and `runTenter`**
   - tenter's host contract (`cli/doc.go:121-133`): arguments handed on unchanged; exits only from main; no OnInitialize, OnFinalize or traverse hooks, since `cobra.EnableTraverseRunHooks` is set only inside `newRoot` (`main.go:412`); no `lym --json` on the path. Covered.
   - Role re-exec `roleCommand` = `os.Args[0]` + `["tenter"]` + role reaches `main`'s dispatch again: covered.
   - `PATTERN-cli-cobra` background documents it: covered.
   - The `PATTERN.md` one-line entry is unchanged. Its rule binds lym modules, and the background says `lym tenter` is no lym module, so this is no finding.
6. **`tenter.ContractOf` gained a placeholders argument**: `areacli/show.go:123` is the only caller, and it passes nil: covered.
7. **go.mod pseudo-version**: no `Pattern-Departure` is needed, since no PATTERN entry governs dependency pins. The commit message states the reason. Covered.
8. **Declared PATTERN changes**: the directive declares none, so there is nothing to check.
9. **Closed-area rule** (`PATTERN-closed-area`, `docs/overview.md:1132`, "lym holds no Landlock or seccomp code of its own"): the Landlock code the binary now links is tenter's module, not lym's own, so this is no finding.

**Findings**

- **F1 — MEDIUM, consistency.** `internal/shuttleengine/template.yaml:15`. The shipped `tenting` key's comment still describes tenter as "the standalone confinement program, looked up on PATH at each launch". It still names "tenter approve" without `lym`, still says "off Linux or with none on PATH", and still says "whether or not tenter is installed". All of these contradict the new `Look` and `ApproveLine`. Evidence: `internal/shuttleengine/template.yaml:15` (grep output in this fork).
- **F2 — LOW, consistency.** `internal/shuttleengine/doc.go:101` and `docs/overview.md:779`. Both still say "no `tenter` found" or "no `tenter`" for the code-run refusal, while the diff rewrote the sibling lines (`doc.go:83`, `overview.md:769`, `overview.md:1190`) to "no lym binary to run tenter, as off Linux". Evidence: `shuttleengine/doc.go:101` (handler read), `docs/overview.md:779` (grep output).
- **F3 — NIT, consistency.** Test fixtures still make up the old message text: `websterengine/beginbatch_test.go:75`, `:81` ("no tenter is on PATH; way forward: install tenter"), `driftengine/compare_test.go:74`, `:77`, `driftengine/capture_test.go:749`, `:754` and `languageconfig/renamecheck_run_test.go:38`, `:64`. They pass because the text is the fixture's own, but they no longer mirror any message production can give. Evidence: those lines in the grep output.

Tool calls:
1. Grep of the repo's md, yaml and go files for old tenter wording ("tenter approve/run", "on PATH", "install"): the manifest had only a partial grep, filtered to Go and non-test files.
2. Grep of the `_bolt` specs and the repo's README and docs for tenter mentions, plus a read of `accountrelaunch_test.go:518-528`: the manifest did not cover stencils, specs or other docs, nor that assertion.
3. Grep for production way-forward text about tenter on PATH, and for tenter assumptions in the test kits: the manifest had not checked the daemon refusal path or the kits.

I created no throwaway repositories.
