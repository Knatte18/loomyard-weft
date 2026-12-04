```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for the code, docs and rules that call, read or describe it.

**Per change: what reads or describes it, and whether it's covered**

- **`toolchainCrash` and `markToolchainCrash` (new, `internal/gatecli/farmattempt.go:663`, `:683`).**
  - The only caller is `runFarmAttempt` (`farmattempt.go:597`). Its doc at `:417-418` now lists the toolchain crash as a no-verdict cause. Covered.
  - The callers of `runFarmAttempt` are `runFarm` (`farmroute.go:329`) and `rerunOnFarm` (`farmroute.go:372`). Both pick the result up through `noVerdict`, via `farmRerunCause` (`farmroute.go:395`) and `budgetRerunVoid` (`budget.go:290`).
  - The `runFarm` doc (`farmroute.go:304`) speaks of no-verdict attempts in general, so it stays true. Covered.
- **`RunRecord.ToolchainCrash` with JSON key `toolchain_crash` (`internal/gateslot/runlog.go:142`).**
  - It is `omitempty`, so records written before this change decode unchanged. `ReadRunRecords` skips only files that fail to decode, so PATTERN-tolerant-records holds.
  - Its field doc, the Outcome doc at `runlog.go:99-100` and `internal/gateslot/doc.go:221` are all updated. Covered.
  - Every other reader of record outcomes skips no-verdict records before it reads anything else: `gateslot/chooser.go:325`, `gatecli/detachwait.go:58`, `gatecli/report.go:247`, and the median rule in `gatecli/doc.go:818`. So the field, and the test counts `markToolchainCrash` leaves on such a record, change nothing for them. Covered.
- **Report row key `toolchain_crashes` (`internal/gatecli/report.go:290`).**
  - The `runReport` doc and `gatecli/doc.go:862` describe it, and `TestGateReport` (`report_test.go`) asserts it.
  - No spec under `_bolt/_lym/specs` and no stencil lists the report keys. `docs/dotnet-hub.md:255` names only `build_runs` and `build_seconds`, which the diff does not change.
  - The report is printed output; no other binary reads it. Covered.
- **New stderr, log and causes line (`markToolchainCrash`).**
  - It reuses the prefix `noVerdictResult` prints (`gate test: <tier> on the farm has no verdict: …`), and `farmRerunCause` adds the rerun line after it.
  - No test or stencil matches the no-verdict prefix apart from `checkNoVerdict` in the integration test, which runs no crash case. Covered.
- **Docs.**
  - `gatecli/farmdoc.go:155-156` is added next to the no-verdict rerun rule (`:157`), and the two agree.
  - `docs/gate-farm.md:182` mentions a rerun after a no-verdict farm attempt without listing causes, so it stays true. Covered.
- **Repository rules.**
  - PATTERN-gate-farm (`PATTERN.md:46`) is not affected: nothing new is sent to the farm and no transport changes.
  - PATTERN-tolerant-records holds, as above.
  - PATTERN-config-key-names does not apply, since no config key is added.
  - PATTERN-file-length: the edit grows `farmattempt.go` by 49 lines to about 715, under the 1000-line cap.
  - No declared PATTERN changes, so nothing to land.
- **Commit message and trailers.** There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. `report_test.go` loosens nothing: the farm row goes from `NoVerdictRuns: 1` to `2` because one record was added, and `ToolchainCrashes: 1` is a new assertion. The `Root-Cause:` trailer names the misclassification in `runFarmAttempt` that the diff fixes.

**Findings**

None. Every member of the affected set the diff touches is updated or stays correct.

**Tool calls** (my context held the in-package call sites but not readers in other packages or docs):
1. A grep for `no_verdict_runs` and `OutcomeNoVerdict` across the repository, to find record and report readers outside the files the diff changes.
2. A grep for report keys and no-verdict cause phrases across Go, markdown and YAML files, plus the PATTERN-gate-farm entry, to find docs that list causes or columns.
3. A grep of the doc files and the `docs/` tree for no-verdict wording, to find passages that list causes.
4. A grep of `docs/gate-farm.md` for its no-verdict and rerun passages.
5. A read of the `docs/gate-farm.md` rerun section, the chooser's outcome filter and the median passage in `gatecli/doc.go`, to check what they say about no-verdict records.
6. A grep for report row keys in docs and in `_bolt/_lym/specs`, then a check of the `docs/dotnet-hub.md` mention, to find any column list the new key would make stale.

I created no throwaway repositories.
