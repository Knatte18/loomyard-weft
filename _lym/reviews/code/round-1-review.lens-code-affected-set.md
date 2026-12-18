```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each thing the diff changes, I found what reads or describes it and checked whether the diff leaves any of it wrong.

**Affected set, per change**

- **New field `RunRecord.SkippedRerun` and type `SkippedRerun`** (`internal/gateslot/runlog.go:161-164`, `:233-239`)
  - Covered: the writer `runSkippedHere` (`farmroute.go:800`) and the reader `runReport` (`report.go:338-341`).
  - Covered: `mergeCopies` (`copies.go:109-166`) needs no change, because the field is set on the result after any copies have merged.
  - Not affected: the other builders of a `RunRecord` (`tierrun.go:443`, `farmattempt.go:893`, `build.go:165/178`, `run.go:739`, `copies.go:66`) leave it nil, which is right for them. `longWait` (`detachwait.go:56`) reads no test counts. `markToolchainCrash` (`farmattempt.go:879`) applies to no-verdict farm attempts, which never reach `runSkippedHere`.
  - Covered: PATTERN-tolerant-records is kept, since the field is additive and `omitempty`.
  - Covered by docs: `docs/gate-farm.md:615`, `farmdoc.go:351-352`, the `runSkippedHere` doc comment (`farmroute.go:772`).
  - Covered by tests: the fallback rows in `farmroute_integration_linux_test.go:296-320` with the assert at `:571`.
- **New report keys `skipped_rerun_tests` and `skipped_rerun_binaries` on `calls` rows** (`report.go:385`)
  - Covered: the `runReport` doc (`report.go:246`), the package doc (`doc.go:880-882`), `docs/gate-farm.md:616`, and `TestGateReport` (`report_test.go:137-146`).
  - No other test decodes `calls` rows (a search for `"calls"` in `internal/gatecli` tests finds only `report_test.go`).
  - No stencil or spec names `gate report` output keys.
  - `docs/overview.md:338` describes the verb only in general terms, so it stays correct.
  - **Not covered:** the help text (`reportCmd` Long, `report.go:54`). Finding F1.
- **Changed fixtures** (the local-run start event and event times, `farmroute_integration_linux_test.go:196-221`)
  - The rows' existing assertions on outcome and failed count are unchanged and nothing was loosened.
- **Commit messages and departures** (all three commits in the range)
  - No commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. No assertion was widened.
- **Declared PATTERN changes**
  - The directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`.

**Findings**

- **F1 — LOW — consistency — `internal/gatecli/report.go:54` and `_lym/landing/summary.md:20`**
  - Summary: commit 64705aef5 removed the only help-text sentence that named `skipped_rerun_tests` and `skipped_rerun_binaries`. The `lym gate report` help now names no new key; the `calls` sentence still reads "slug, gate key, start and test counts". The change description still says, at `summary.md:20`, that "the report's help text … name[s] the new fields", which the diff does not bear out.
  - Evidence: `git show 64705aef5` (the removed line under `report.go:54`); `report.go:54` as it stands; `summary.md:20`.
  - Fix, either of:
    - name the two keys in the existing `calls` sentence in fewer bytes, for example "…start, test counts and skipped_rerun_tests/_binaries by call_id…", staying within the Long byte cap;
    - or drop "the report's help text" from `summary.md:20`.

Tool calls (4 in total, no throwaway repository created):
1. A grep for readers of report keys and `BudgetRerun`, and for every non-test `RunRecord{}` builder. The manifest did not list the other record writers or the docs that name `gate report`.
2. `detachwait.go:40-110`, the `loom-status-spec` grep, and a search of docs for `lym gate report`. This checked the record readers outside report.go and the docs that describe the report.
3. A grep of stencils and specs for `gate report`. Stencils were not in the manifest.
4. A grep of tests that decode `calls`, plus a search for the Long byte-cap definition. This looked for other assertions on the report output shape.
