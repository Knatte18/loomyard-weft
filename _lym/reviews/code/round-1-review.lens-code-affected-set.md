```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I checked what the diff's changes force outside the lines it touches. It leaves nothing wrong, so this lens has no findings.

Per change, what reads or asserts it, and whether it is covered:

1. **`dotnetFarmRig.gate` returns all of the call's records instead of only the latest.**
   - Callers: the packages test at `internal/gatecli/farmdotnet_integration_linux_test.go:302` and `:330`, and the umask test at `internal/gatecli/farmdotnetumask_integration_linux_test.go:28`. All three are updated.
   - The refusal subtest throws away the second return, so it is unaffected.
   - Nothing outside those two files uses `dotnetFarmRig` or `newDotnetFarmRig`, per a search of `internal`. Covered.
2. **The `gate` doc comment says the records come "in the order they were written".**
   - `farmRig.records` sorts by `WaitStart`, not by write order (`internal/gatecli/farmrun_integration_linux_test.go:368-377`).
   - The farm attempt's record takes the call's wait start (`internal/gatecli/farmroute.go:428`). The rerun's record takes its own later wait start (`internal/gatecli/farmroute.go:718`, `internal/gatecli/run.go:801-802`).
   - Within one call, sorting by wait start therefore gives the write order, and the comment holds for this rig. Covered.
3. **New `farmRunOf` helper.**
   - Only the two target tests call it. It lives in a `_test.go` file, so `PATTERN-test-only-code` holds.
   - No PATTERN entry or `pattern/` background names it. Covered.
4. **Changed assertions on the farm attempt and the verdict.**
   - Docs that name these tests: `docs/research/farm-build-store-timing.md:61-68` and `docs/research/speed/test-speed-remeasure-2026-12-07/report.md:77-92` and `:229-230`.
   - Both are measurement reports, which the prose rule exempts. The diff renames no test, so neither report is left wrong. Covered.
5. **Repository rules.**
   - `PATTERN-test-speed`: no new test, and the tier calls are unchanged.
   - `PATTERN-test-isolation`: the farm is still started through the rig.
   - `PATTERN-test-only-code`: the helper is in a test file.
   - No PATTERN entry is declared in the directive, so "Declared PATTERN changes landed" has nothing to check. Covered.
6. **Commit messages and departures.**
   - Commit 6ad4d90e9 carries no `Pattern-Departure:` trailer, and nothing in the diff needs one.
   - Its `Root-Cause:` trailer names the tests reading the call's last record, which is what the diff changes. Covered.
7. **Stencil wording.** The diff changes no stencil. Not applicable.

Outside this lens, for the handler: other farm integration tests still read the hub's last record. These are `internal/gatecli/farmpython_integration_linux_test.go:258` and `internal/gatecli/farmrun_integration_linux_test.go:805,895,981,1196`. They run Python or Go fixtures, not .NET, so the decision record does not ask for them to change.

Findings: none.

Throwaway repositories created: none.

Tool calls:
- grep for `dotnetFarmRig`, `newDotnetFarmRig`, `farmRunOf` and the test names across `internal`, `docs` and `pattern`: the manifest had no callers outside the target files.
- grep of the three research docs for the test names: to see which docs name the changed tests.
- grep for the root-mode test and other readers of the last record in `internal/gatecli` tests: to find sibling readers of the same record shape.
- Read of `internal/gatecli/farmrun_integration_linux_test.go:350-389`: `farmRig.records`' sort order was not in the manifest.
- grep for `rerunWait` in `internal/gatecli`: to find the rerun record's `WaitStart`, which decides the order the `gate` comment claims.
