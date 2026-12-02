```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, name the test row that would fail if it broke.

Per behaviour, the test that pins it:

- Removal of `Scope` (`internal/areaengine/area.go:73-77` at base): the diff adds no behaviour here. The function is gone, so it needs no test, and the rows that covered only it went with it. Nothing outside `area_test.go` called it (my grep found no other `areaengine.Scope(` caller), so no other test changes. No test needed.
- Supervisor scope name, `SupervisorScope` (unchanged code, assertion moved): pinned by `TestSupervisorScope`, `internal/areaengine/area_test.go:18`. Its expected literal `"lym-area-lym-hub-0123abcd.scope"` and key match the old row (base `TestScopeNames` "Supervisor" row). The assertion is just as strict, so nothing is loosened.
- Per-kind scope name forms `<key>-pane-42`, `-run-7` and `-attach-1234` (formerly asserted through `Scope`): their string forms are still pinned for the parser side.
  - `TestIsScopeOf` rows "Pane", "Run" and "Attach" (`area_test.go:35-37`).
  - `TestParseScope` rows "Pane", "Run" and "Attach" (`area_test.go:70-72`).
  - All six use the same literals the removed rows used. No production code builds these names any more, so no builder needs a test.
- Removal of the `strconv` import: no behaviour.

Findings: none.

Tool calls: none. The inherited context already held the diff, the whole `area.go` and `area_test.go`, and the grep for callers.
