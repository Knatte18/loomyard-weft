```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I checked what else reads, asserts or describes it, and whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

- **Counter kinds declared in `internal/langtable`, with `gateslot.CounterPytest`, `ResultsTRX` and `ResultsJUnit` removed.**
  - Production Go: no stale reference left (grep for the old names finds only test constants and the new langtable names). Covered.
  - `gateslot/template.yaml` and `gateslot/doc.go`: covered.
  - `pattern/PATTERN-language-table.md`: covered.
  - `PATTERN.md` index line for `PATTERN-language-table`: not covered (finding 4).
  - `docs/languages.md` "Kinds" table: not covered (finding 2).
  - `docs/overview.md:1145`: not covered (finding 3).
- **`counterKinds` registry; vitest's results words, its refused `--outputFile` words and `--passWithNoTests`.**
  - `countersdoc.go`, `template.yaml`, `TestResultsArgsRefusal`, `TestStartInvocationResults…`, `TestFarmRunRequest`: covered.
  - `internal/gatecli/farmdoc.go:127-129`: not covered (finding 1).
- **`farmcore.RunFacts` declared facts set in `farmroute.go`.**
  - `placement_test.go`, the `TestFarmBar` rows and `docs/gate-farm.md:242-243`, which still reads correctly for every kind: covered.
  - `farmdoc.go:127-129`, the same placement prose: not covered (finding 1).
- **`farmwire` `JUnitResults` becomes `ResultsFormat`, `ProtocolVersion` 11 to 12.**
  - `pairing_test` key list, `runner.go`, `runsession.go`, the farmlisten socket test, the farmserve runner test: covered.
  - `farmwire/doc.go:44` is still accurate: covered.
- **lymdirs D6 roots; uv-lock `settings` sets `UV_FIND_LINKS`; the python row's `run_settings` line removed.**
  - `docs/python-hub.md:196,204-205`, `docs/gate-farm.md`, `docs/languages.md:92-94`, `farmserve/doc.go`, `farmlisten/doc.go`, `uvlock.go`, `TestRunSettings`, `trim_test`, `language_test`: covered.
  - No stale `pythonwheels` or `FarmPythonWheelsDirName` outside the diff. The only leftover is the test fixture name `testdata/pythonwheels` (`farmpython_integration_linux_test.go:37`), a fixture directory and not the farm's cache. Covered.
- **Trim item `itemHeldWheels` becomes `itemHeldParts`, with `ownSharedParts`.**
  - `trim_test.go` and the `farmserve/doc.go` trim paragraph: covered.
  - `pattern/PATTERN-sole-parsers.md:23` names `heldWheelsItem`, which still exists: covered.
- **Commit messages and departures:** no `Pattern-Departure:` or `Loosened-Check:` trailer in the range. No `PATTERN.md` changes are declared in the directive, so "Declared PATTERN changes landed" raises nothing.

**Findings**

1. MEDIUM, consistency: `internal/gatecli/farmdoc.go:127-129` still says a farm tier "must count with `go-json`, `vstest` or `pytest`", with a placement line for pytest only.
   - The diff lets a `vitest` tier go to the farm: its declaration in `internal/langtable/counters.go:69` sets no bar but `OneInvocationPerResultsFile`.
   - The diff's own farm attempt test sends one there (`farmattempt_integration_linux_test.go`, the vitest row).
   - The doc should name `vitest`, or state the rule through the declaration's facts.
2. MEDIUM, consistency: the "Kinds" table in `docs/languages.md:108-117` has no row for the counter concern.
   - The table lists every concern with its kinds and its registry.
   - The diff adds the counter concern, with `counterKinds` in `internal/gatecli/counterkinds.go`, and adds it to `PATTERN-language-table`'s registry list, but not to this table.
   - The change description says the docs name the new concern.
3. LOW, consistency: `docs/overview.md:1145` says tiers are "counted by its `go-json` or `vstest` counter", which leaves out `pytest` and now `vitest`.
   - This was already stale before the diff (pytest was missing); the diff adds a fourth kind the line omits.
4. LOW, consistency: the `PATTERN.md` index line for `PATTERN-language-table` still reads "code only behind a kind a row names".
   - Its background now says a counter kind is named by a hub's tier and not by a row (`pattern/PATTERN-language-table.md`, the bullet the diff adds).
   - The one-line summary contradicts the background it links to.

I created no throwaway repositories.

Tool calls:
1. Grep for old names (`pythonwheels`, `JUnitResults`, `pytestCounter` and the like) across the repo: my context had only the diff and a few call sites, not every reader.
2. Grep of docs, pattern and template for `UV_FIND_LINKS`, `--junit-xml` and counter lists: to find prose outside the diff.
3. Read of the `docs/languages.md` Kinds table and the counter mentions in docs: the table was not in my context.
4. Grep for pytest and vstest placement wording in the farm docs: to find counter-specific placement prose.
5. Read of `farmdoc.go:120-135`, `docs/gate-farm.md:236-246` and `farmwire/doc.go:38-48`: to confirm the wording around those hits.
