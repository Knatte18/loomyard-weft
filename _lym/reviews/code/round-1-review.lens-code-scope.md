```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the board entry's goal points, with the decision record alone as the answer key.

**Goal points.** Under `## Goal` there is no plan and no `Added after Discussion` entry.
- G1, D1 whole: one table with the rows go, none, dotnet and python, read by every listed site.
  The sites are gateslot's red-first map, scoperSources and validation; gatecli's scope.go, tiers.go, run.go, only.go, green.go and farmroute.go `scoperLanguages`; the buildcache trim map; and beamcli's dobbyprime skip.
  The validation message names the table's names, and `own` and `card` run as diff, with a stderr line for card under python.
- G2: the python row sets red-first mode unsupported and no farm language.
- G3, D2 whole: `internal/pythonimpact`, wired as the python row's diff scope.
- G4, D10: `py` in shellguard's `sourceFilePattern`.

**Changes and what each traces to**
1. gateslot `scoper.go` (new) and `config.go`: the table, `LookupScoper`, `ScoperRow`, `RedFirstMode` and `NarrowingTrusted` read the row, the old constants are moved out, and validation uses `scoperNameList` → G1. The python row → G2.
2. gateslot `config_test.go` (`TestScoperRows`, the scoper-python row, the unknown-scoper message) → G1 acceptance criterion.
3. gateslot `redfirst.go`: the `RedFirstUnjudgedExit` comment → forced by G1.
4. gatecli `scope.go`: `CardAsDiff` with its stderr line, the `switch row.Scope`, `OwnAsDiff`, `tier0BaseScope` and `narrowDiffOnlyTiers` → G1; the `pythonScope` case → G3.
5. gatecli `tiers.go`: the card tag-tier check, the `--guards` refusal and the no-test line taking its noun from `TestUnit` → G1, with the noun forced by the python row.
6. gatecli `run.go` (guard scan, `unrunProjectLines`, tmux refusal), `only.go` and `green.go` → G1. The struct realignment in `green.go` comes from gofmt, forced.
7. gatecli `farmroute.go`: `farmLanguage` reads the row → G1. The new `farmBar` case for an empty farm language → G2, which needs it to keep python runs on this machine.
8. gatecli `dotnetscope.go`: `diffScopeByDir` and `dotnetShare` are extracted, and the error text changes from "test projects" to "scope" → forced by G3's wiring sharing the per-directory loop.
9. gatecli `pythonscope.go` (new) → G3.
10. gatecli `redfirst.go`: `noteScoper` and the help and doc text → forced by G1/G2, since the "neither go nor dotnet" wording is wrong once python also exits unjudged.
11. gatecli `doc.go` → forced docs for G1/G2/G3.
12. `buildcache.go`: the trim map is keyed by `BuildCache` → G1.
13. beamcli `dobbyprime.go` → G1.
14. `internal/pythonimpact/*` (lexer, derive, narrow, doc, tests, `TestMain`) → G3.
15. shellguard `rows.go`, `rows_test.go` and `rows_integration_test.go` → G4, plus its acceptance criterion.
16. `docs/overview.md`: the directory-tree line, the red-first wording and the scoper-table and python sentences → forced docs for G1/G3.

**Goal points and the changes that build them**
- G1: changes 1, 2, 4, 5, 6, 7, 12 and 13, with 3, 10, 11 and 16 forced.
- G2: changes 1 (python row) and 7 (`farmBar` case).
- G3: changes 9, 14 and 4 (dispatch), with 8, 11 and 16 forced.
- G4: change 15.

**Findings:** none.
- Every change traces to a goal point or is an edit a traced change forces.
- Every goal point is built.
- No `Pattern-Departure:` trailer is in the range, and none is needed.

No throwaway repository created.

Tool calls:
1. `ls _lym/plan` plus a count of `Added after Discussion` in the record: to confirm the answer key is the decision record alone with no added entries, which my context had not established.
