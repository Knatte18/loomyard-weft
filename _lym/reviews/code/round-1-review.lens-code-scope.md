```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff to the board entry's goal points.

**Goal points** (the record has no `Added after Discussion` entry)

- **G1:** the shell guard reads every hub language, with `shuttle.deny_python` still respected.
- **G2:** session settings are merged over the languages.
- **G3a:** build caches are trimmed for every hub language.
- **G3b:** the machine setup report reads every hub language.
- **G4:** `lenses.lens_set` is a list, each lens used only on files of its language; a single name still reads.
- **G5:** each plan glyph is judged by its file's language, with no need for `language: none`.
- **G6:** it holds for any combination and any scoper; code that chooses between languages names none.
- **G7:** a test goes over every row of the table.

**Per change**

| change | traces to |
|---|---|
| `Config.HubLanguageRows`; `LaunchGuards.Languages` with `tierScopers` as the fallback | G1, G2, G3a, G6 |
| `shellguard.Rows(hub...)`, `knowsEveryLanguage`, `foreignScriptInterpreters` | G1, G6 |
| claude and codex engines, `shuttleengine.Config.Languages` | forced by G1 |
| `sessionEnv` merge, `envconfig` doc | G2 |
| `buildcache.Trim` over rows, a shared cache trimmed once | G3a |
| dobby line, cleanup segment's `caches` list | forced by G3a (one report per language) |
| `HubNeeds.Languages`, `hubSetupNeeds`, help text | G3b |
| `LensSet`, `lensset.go`, `Overlay.Compose`, selection handling in `configengine`, `ConfigOpenMaps` | G4 |
| `configreg` fingerprint over the composed document, `lenses` leaf import of `langtable` | forced by G4 |
| `reflanguage.go`, `RefReadings`, `ParseRef`, `ParseRefIn` | G5, G6 |
| Go checks run for any plan that names Go code: verify checks, rename-leaves-test, doc-go, test-tier, caller coverage, delete order, build constraints | G5 |
| `ResignsMember` per target, `RebindResigns`, batch boundary | G5 |
| `ParseMintedID` and the csharp minted-id parse removed; `*Plan` dropped from the `alphabetCode` functions | G5, G6 |
| `declarationNamed` tries each reading of a `Create` handle | G5 |
| `handle-malformed` for a Go file unit under any glyph alphabet | G5 |
| `ReviewExempt`, `IsTestFile` by the file's own row | G5 |
| `plan-language-mismatch` no longer suggests `none`; the `glyph-malformed` hint names the source-file route | G5 |
| specs, plan-overview stencil, `docs/`, research outcome and index, `PATTERN-language-table` | forced by G1–G5 |
| renamed alphabet scan test, dropped exemptions, lowered file-length ratchet | forced by G5 |
| test edits and new helpers | G7, or forced by the changes above |

No change traces to no goal point.
The Go extras of `internal/gatecli` are untouched, as the entry asks.
`cardSeeds` in `internal/gatecli/scopekind.go` still seeds by the plan's language alone; that is task 3 of the research list, outside this entry.

**Per goal point**

| goal | built by |
|---|---|
| G1 | guard, launch guards, both engines |
| G2 | `sessionEnv` |
| G3a | `buildcache`, dobby, cleanup |
| G3b | `machinesetup`, `machinecli/setup.go` |
| G4 | `lenses`, `configengine` |
| G5 | `planparser`, `planglyph`, `batcher`, `loomshed` |
| G6 | the changes above; the remaining choices go through the row's plan kind or its glyph alphabet |
| G7 | built for the guard (alone, ordered pairs, all), launch languages, session settings, cache trim, lens sets and `ParseRef`; **not built for the machine setup report** |

**Findings**

1. **MEDIUM, class `scope`**, `internal/machinesetup/report_test.go:173`
   - **Summary:** the setup report has no test over the rows of the language table, which the entry asks for ("Prove it with a test that goes over every row of the table").
   - **Evidence:** `TestReport` runs on a hand-made table of `alpha`, `beta`, `gamma` and `omega`. Its new case gives one hub two languages, set directly in `HubNeeds.Languages`.
   - **Evidence:** `hubSetupNeeds` (`internal/machinecli/setup.go:72`) is where the hub's languages are read from its gate config. My search found no test that calls it; `internal/machinecli/setup_test.go` builds the command over a hand-made machine. If it returned `gate.Scoper` alone again, no test I found would fail.
   - **Fix:** extend existing tests, with no new top-level function. Add a case where a hub names every row of `langtable.Shipped()` and the report lists each row's machine programs. Have a test that already loads a hub config reach `hubSetupNeeds` with a tier of another language.

**Tool calls**

1. Searched for callers and tests of `hubSetupNeeds`, `HubNeeds` and `Session.Settings`, and read the fixture table of `report_test.go`. My context held only the diff hunks of that test. Part of the output was saved to a file.
2. Read the rest of that saved output, and searched for tests of `lym machine setup`. My context lacked `setup_test.go`.

I created no throwaway repository.
