```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. For each change in the diff, find every caller, test, doc, fixture and rule that reads or asserts it, and check whether the diff leaves any of them wrong.

**Per change, the set found and whether it is covered:**

1. **`TestPreflight_StaleStampReconcilesBeforeTheCleanCheck` and `TestPreflight_ReconcileFailureWarnsAndGoesOnToTheCheck` deleted and folded into `TestPreflight_Scenario` as steps.**
   - Set found:
     - `docs/research/speed/*`: `testmap-use-cases-2026-11-18/data/tests.tsv:2729-2730`, the two redundancy surveys' `candidates.tsv` and `internal_preflightshed.json`, `test-time-measure-2026-11-27/report.md:196`, and `test-time-remeasure-2026-12-06/report.md:327` with its tsvs.
     - `docs/benchmarks/test-package-cost-ranking.md:80`, which reads 225/225/4/10.
     - `docs/benchmarks/test-redundancy.md:2048`, which does not name the deleted tests.
   - Covered. Every hit is a measurement report or research data, which `prose`'s measurement-report exception and the research-preamble rule leave as records of past runs. The redundancy report was already stale before the diff (it names `TestNewPreflight_CarriesToldName`). No gate config, stencil or `PATTERN.md` names the deleted tests.
2. **Helper `deleteBoardLensesDefault` removed from `internal/preflightshed`.**
   - Set found: `internal/loomcli/smoke_helpers_test.go:511` and its callers, `smoke_prebootstrap_integration_test.go:68` and `resumerefusal_integration_test.go:46`.
   - Covered. That is a separate function with the same name in another package, and nothing there depends on this package's copy.
3. **Hub-backed cancelled-context step dropped.**
   - Set found:
     - `TestCall_CancelledAtEntryReturnsErrorNotStuck` (`preflight_test.go:55-69`) asserts the same two things, error non-nil and outcome neither Done nor Stuck.
     - The `//testtiming:keep` reason at `preflight_test.go:31` names "the cancelled-call test".
   - Covered. That test still exists, so the keep reason still points at a live test. The rubric's "Loosened checks" does not apply, because another file still holds the dropped assertions, no looser.
4. **`//testtiming:keep` reason at `findings_test.go:20`, which names "the broken-precondition test".**
   - Covered. That step is kept unchanged in `TestPreflight_Scenario`.
5. **File header changed to "one hubforge fixture hub" and "the hub reconcile ahead of the check".**
   - Set found: `testmain_integration_test.go:3`, which says "The sibling preflight_integration_test.go spawns git through hubforge fixtures".
   - Covered. It is still true.
6. **New helper `requireNoStamp`.**
   - Set found: its only callers are the two steps in the same file.
   - Covered.
7. **The repository's rules.**
   - Checked against `PATTERN-test-speed`, `PATTERN-test-isolation` and the test-economy rule:
     - One parallel top-level test over a shared fixture, with the comment naming that fixture (`preflight_integration_test.go:85`).
     - `tiergate.Require(t, 1)` kept.
     - A hubforge fixture.
     - The top-level count goes down (10 to 8), and no new top-level test was added.
   - No departures. There is no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer on d7f11af, and none is needed. No PATTERN changes are declared and the diff makes none, so "Declared PATTERN changes landed" raises nothing. The diff touches no stencil.

**Findings:** none.

Tool calls:
- One grep for the deleted test names, the deleted helper and the dropped step's name across the repository, plus a grep of `docs/benchmarks` for the package. The manifest held no search for docs, fixtures or other callers that name them.
- One read of the `internal/preflightshed` section of `docs/benchmarks/test-redundancy.md`, plus a grep of `PATTERN.md` and `pattern/` for the package. I needed to know whether that report or a rule document names the deleted tests.

I created no throwaway repositories.
