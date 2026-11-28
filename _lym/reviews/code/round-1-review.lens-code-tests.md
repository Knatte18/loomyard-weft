```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Behaviour → test that pins it**

1. A billed tier, a manual tier and a key with `reuse: false` keep their invocation even when a whole entry exists (`greenRun.reuses`, `subtract`). Pinned by the new rows of `TestGreenRecord`'s subtract table (`internal/gatecli/green_test.go:150-153`), and end to end by the new `TestGateTest_Scenario` case (`internal/gatecli/test_integration_test.go:916-957`).
2. `gate.gates.<key>.reuse` decodes from yaml and `GateKey.Reuses` treats an absent key as true. Pinned by the same scenario case, which uses `"reuse": false` and also carries `tier0` under a key without the setting.
3. A key with `reuse: false` still records its passes, and the entry names its own run. Pinned at `test_integration_test.go:952-955`.
4. `recordPass` stores `Run` from `end.log`, and `runEnd.log` comes from `report`. Pinned at `test_integration_test.go:953` and through `reused_from` at `:905`.
5. `reportCarried` writes `ReusedFrom` on the carried run record. Pinned at `test_integration_test.go:904-907`.
6. `subtract` appends a whole entry's `Run` to `reusedFrom`, and `""` for an entry that names no run. Pinned at `green_test.go:154-155`.
7. `covered` returns `*greenEntry` instead of a bool. Pinned by the existing `TestGreenRecord` covered table, updated at `green_test.go:125`.
8. `newestWholeAncestor` returns the entry, and `diffBaseGroups` reads `.Commit`. Pinned by `TestGreenRecord_NewestWholeAncestor` (`green_test.go:353`) and the existing scope integration tests.
9. An inert-history carry passes the ancestor's `Run` into `reusedFrom` and into the whole entry `recordInertCarried` writes (`carriesOverInert`, `inertCarry.run`). **No test.** The inert cases in `scopes_integration_test.go:354-435` assert only that no command ran and the "every changed file is inert" line. None asserts `reused_from` on the carried record or `Run` on the written entry.
10. `reusedLine` text: it drops repeated logs, renders an unnamed run as "an earlier run whose log the record does not name", and prints before the summary line. **No test.** The line is stderr wording read only by a human or agent, so it is exempt from layout tests. The machine form it duplicates, `ReusedFrom`, is covered by items 5 and 6.
11. A call with manual flags and no gate key never opts out (`gate != ""` in `openGreen`). **No direct row.** Existing carry scenarios with manual flags exercise it implicitly.
12. `lym gate report`'s `carried` column. The diff does not change it; the existing `report_test.go` covers it.

**Findings**

1. **MEDIUM, design.** Location: `internal/gatecli/green.go:384-387` and `:441-452` (inert carry and `recordInertCarried`).
   - Summary: no test checks the run an inert-history carry names. Neither `reusedFrom`/`reused_from` nor the `Run` that `recordInertCarried` copies onto the new whole entry is asserted, and the change description says such an entry keeps the ancestor entry's run.
   - Evidence: no row in `green_test.go:145-158` sets up an inert carry, and the inert cases at `internal/gatecli/scopes_integration_test.go:354-435` assert neither field.
2. **LOW, design.** Location: `internal/gatecli/green_test.go:157`, the row "a package entry naming every target carries under the go scoper".
   - Summary: the row carries the whole invocation through package entries, yet expects `reusedFrom` to be nil (`wantReused` unset). It therefore pins a carried tier that names no earlier run, against the entry's "reports it as reused, naming the earlier run".
   - Evidence: in `green.go:404`, the `len(remainder) == 0` branch appends nothing to `plan.reusedFrom`, and `covered` (`green.go:191-202`) returns no entry runs for package entries.
   - The correctness lens owns the code defect; from this lens, the test asserts the wrong value.

**Tool calls**
- grep of the test files for `reusedLine`, `inertCarried`, `ReusedFrom`, `Run:` and `reuse`: the manifest did not list which tests assert the new fields.
- grep of the test files for `inert` and stderr assertions: needed to confirm whether any inert-carry test asserts the named run.
