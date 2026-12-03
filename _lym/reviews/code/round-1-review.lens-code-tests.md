```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: map each critical behaviour the diff adds or fixes to the test that pins it, and judge the two added rows.

Per critical behaviour:
- No production behaviour changes. The diff edits comments in `doc.go`, `farmroute.go` and `run.go`, and adds two rows to one table. So no behaviour is added or fixed that could land wrong code, lose data or corrupt a record. The record's added entry agrees: "No bug fixed: comments and test rows only".
- The `--host` side of `asksForFarm` printing the stays-local line is pinned by the row `a --host farm call with the farm disabled says why`.
  - `farmroute_integration_linux_test.go:113-115`: it sets `placeOn ""`, `host farm` and `Enabled false`.
  - `farmBar` returns "gate.farm.enabled is false" (`farmroute.go:131-132`), and `asksForFarm` is true only through `request.host` (`farmroute.go:166`).
  - The row would fail if `asksForFarm` dropped its host clause.
- A call that did not ask for the farm staying silent is pinned by the row `a tier kept off the farm under an auto host stays silent`.
  - `farmroute_integration_linux_test.go:117-119` and `:255-257`: `farmBar` returns the `NoFarm` reason (`farmroute.go:156`), and `asksForFarm` is false.
  - The row would fail if the line printed regardless of `asksForFarm`, since that line holds "not the farm".
  - `noFarm: true` alone does not trip the silence check. A non-empty bar leaves `onFarm` false (`run.go:617`), so the fallback-cause line at `run.go:636` is never reached.
- The rig settings match states a real call can be in:
  - Farm disabled leaves `placeOn` empty (`run.go:198`), as the `--host` row sets it.
  - An `auto` `placeOn` with no `--host` is a hub-worktree call with the farm on (`run.go:198-199`), as the silent row sets it.
- Economy: both cases are rows in the existing table-driven test, not new tests, and the record's added entry asks for exactly these two rows. No redundancy: the existing farm-host row reaches the line only through `placeOn` (`:109-111`), so no other row covers either new case.

Findings: none.

Tool calls: none. The context already held the diff, the test table, `farmBar`, `asksForFarm`, `runGreenAware` and the `placeOn` resolution.
