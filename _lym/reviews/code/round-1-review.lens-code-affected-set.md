```yaml
lens: code-affected-set
outcome: reported
```

Task: run the code-affected-set lens over the driftcli test cut. For each thing the diff changes, I found what reads or asserts it and checked whether the diff left any of it wrong.

**Change → affected set (covered or not)**

1. `TestCheck_PrintsTheFindings` renamed to `TestCheck_PrintsTheUnexpectedCell`, and `TestCheckResultWouldPass` renamed to `TestCheckResult`.
   - The old names still appear only in measurement reports under `docs/research/speed/` (`tests.tsv`, `redundant/internal_driftcli.json`, `test-time-measure` `report.md` and `calls.tsv`, `test-time-remeasure` `calls.tsv`). Those reports record past runs and are exempt from staying current. Covered.
   - The driftcli row of `docs/benchmarks/test-package-cost-ranking.md:77` is also a measurement table. Covered.
2. `writeDriftConfig` and `writeRunStatus` now replace the inline copies in the anchor and check tests.
   - Both are defined at `capture_integration_test.go:123,135`.
   - Nothing reads the removed `state` and `configengine` imports, so dropping them is right. Covered.
3. The output keys of `checkResult` (`cli.go:178`: `would_pass`, `skipped`, `faults`, `unexpected`, `findings`), as the diff changes their assertions.
   - `would_pass`, `skipped` and `faults` are asserted by the `TestCheckResult` rows. Covered.
   - `unexpected` is asserted by `TestCheck_PrintsTheUnexpectedCell`. Covered.
   - `findings` is now asserted by no test in driftcli. **Not covered.** No stencil names the key (`darn-fragment-sealed-expectation.md:12` and `webster-prefix-fork.md:38` mention `lym drift check` but not its keys).
4. The refusal `lym drift capture` returns on a capture that has already failed (`cli.go:240-241`, which returns `FailedCaptureError`).
   - The engine's `outcomeCase` rows (`capture_test.go:73-77`) assert the text of that error.
   - No test now asserts that the built verb returns it. **Not covered.**
5. The edited comments and headers.
   - The new header of `check_integration_test.go:3-4` is accurate. Covered.
   - The doc of `TestCheckResult` is accurate. Covered.
   - The subtest comment at `capture_integration_test.go:219-220` is left stale. **Not covered.**
6. PATTERN and commit message.
   - The rendered directive declares no PATTERN changes, so there is nothing to land.
   - No `Pattern-Departure:` trailer is present.
   - The commit message's claims match the diff: the engine holds the skip, the baseline fault, and the reason and refusal text; the tier-0 table holds skip and faults. Covered.

**Findings**

- **MEDIUM**, design. `internal/driftcli/check_integration_test.go:118-129`
  - The `findings` key that `lym drift check` prints lost its only assertion: the removed loop over `"profile.txt"`, `old "value: old"` and `new "value: new"`.
  - `TestCheckResult` asserts only `would_pass`, `skipped` and `faults`, so dropping `"findings": report.Findings()` at `cli.go:178` would break no test.
  - `TestCheck` proves the wording of `Findings()` (`check_test.go:123`), but not that the verb prints it.
  - Evidence: `cli.go:178`, `checkresult_test.go:330-339`, and diff lines 198-203.
- **MEDIUM**, design. `internal/driftcli/capture_integration_test.go:221`
  - The verb's own refusal of a capture that has already failed (`cli.go:240-241`) is now asserted nowhere. The result of `lymRun` is thrown away.
  - The old assertion only fired on one branch of a race (`if !env.OK`), but it was the only proof. The engine tests prove the text of `FailedCaptureError`, not that `startMainCapture` returns it.
  - `startMainCapture` refuses under `go test` (`cli.go:201-203`), so no in-process test can reach that path.
  - Evidence: `cli.go:236-242`, `capture_test.go:73-77`, and diff lines 64-72.
- **LOW**, consistency. `internal/driftcli/capture_integration_test.go:219-220`
  - The comment still says the verb "either starts the child and succeeds, or refuses with the capture's reason". The subtest no longer checks either outcome, so a reader would take it for an assertion.
  - It should say the subtest ignores the verb's result because of that race, or the refusal check should come back.
  - Evidence: `capture_integration_test.go:219-221`.

Tool calls:
1. A grep for the old and new test names across the repository, plus the PATTERN and docs mentions of driftcli and the readers of the `would_pass` and `findings` keys. My context held none of the references outside the package.
2. A grep for docs and stencils that name `lym drift check`, plus the driftcli cost-ranking row. This was to find what reads the printed keys.

I created no throwaway repository.
