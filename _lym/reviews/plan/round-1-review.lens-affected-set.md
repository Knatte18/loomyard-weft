```yaml
lens: affected-set
outcome: reported
```

affected-set lens: what each card's change forces outside the card, and whether a card covers it.

**Per change: the affected set and the cards that cover it**
- Cards 2 and 3 shrink `wait.go`. Affected: the `"internal/shuttleengine/wait.go": 2153` entry in `cmd/lym/filelength_test.go:52`, and `completionsignal_enforcement_test.go`, whose six scanned files stay and which reads no new file. Covered by cards 2 and 3.
- Card 4 changes `accountrelaunch.go`. Affected: callers in `wait.go:374`, `loadturn.go:293` and `apierrorretry.go:285`, all with signatures unchanged. `accountrelaunch.go` has no ratchet entry. Nothing to cover.
- Card 1 moves about 65 root fake types into `fakes_test.go`. Affected: the root rows of `docs/research/no-fake-other-modules/shuttle-reed.md` that cite their files. Production comments (`doc.go:22,498`, `engine.go:2`) name only kept enforcement tests. Covered by card 9, step 6.
- Card 10 moves the `claudeengine` builders into `lines_test.go`. Affected: `shuttle-reed.md:94`, which cites `events_test.go`, `signals_test.go`, `batchingnudge_test.go` and others. Covered by card 14, step 6 ("card 10 moved").
- Card 15 moves the `codexengine` helpers and `fakeUserSetupSource` into `fixture_test.go`. Affected: `shuttle-reed.md:106,107`. Covered by card 20, step 6.
- Card 13 deletes `pluginhook_integration_test.go`, `statusline_integration_test.go` and `envfile_integration_test.go`, and eight tests in `hookcmd_integration_test.go`. Affected:
  - `shuttle-reed.md:97`, which cites `envfile_integration_test.go`.
  - The helpers `runHookCommand` (also read by the deleted statusline file), `writeExecutable`, `cacheDue`, `cacheText`, `requireProcessGone` and `pluginHookDeadline`, which no file other than those card 13 names reads.
  - The research and benchmark files under `docs/research/speed/` and `docs/benchmarks/test-redundancy.md`, which are measurement reports and exempt under D8.

  The helpers are covered by card 13. **The `shuttle-reed.md:97` row is covered by no card** (finding F1).
- Card 19 deletes `guards_run_test.go` and `hookrun_test.go`. Affected: `shuttle-reed.md:106,107,111`. Covered by card 20, step 6, which names both files.
- Card 17 cuts `TestRunSandboxProbe` to three rows. Affected: `shuttle-reed.md:107`, which cites `sandbox_test.go`, and that file stays. Nothing more to cover.
- Cards 11 and 16 move `TestBatchingNudge` rows into the new tables. Affected: `shuttle-reed.md:94,106`, which cite `batchingnudge_test.go`, and that file stays. No outside reader of a row name was found.
- Cards 12 and 18 widen the `Prepare` flows. No outside reader.

**Findings**

F1
- severity: LOW
- class: consistency
- location: `_lym/plan/14-claude-cut.md`, step 6
- summary: Card 14's D8 update covers only what "card 10 moved or this card removed". `docs/research/no-fake-other-modules/shuttle-reed.md:97` cites `envfile_integration_test.go`, which card 13 deletes. Card 20's step 6 updates only the `codexengine` rows, so no card updates this `claudeengine` row. The fix is to widen card 14's step 6 to cover what card 13 removed, naming the row-97 citation of `envfile_integration_test.go`.
- evidence: `docs/research/no-fake-other-modules/shuttle-reed.md:97`; `_lym/plan/13-claude-hook-table.md` (Delete list); `_lym/plan/14-claude-cut.md`, step 6

Tool calls:
1. Grep of production files in the three packages, and of `internal`, `cmd`, `pattern` and `docs`, for test names and `_test.go` paths: the manifest lacked the outside text that names these tests.
2. Grep of `shuttle-reed.md` for the deleted and changed test files, and a repo-wide grep for the removed test names: the manifest lacked the inventory rows those cards affect.
3. None further.

No throwaway repository created.
