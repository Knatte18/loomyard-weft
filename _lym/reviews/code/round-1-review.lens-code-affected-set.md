```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I listed what reads, asserts or describes it, and whether the diff leaves that text right.

**Set per change**

- **`PATTERN.md` index lines for `PATTERN-refusal-way-forward` and `PATTERN-test-speed`.** The directive's constraints list renders both lines in their new text, and the diff lands them. Covered.
- **`pattern/PATTERN-refusal-way-forward.md` test bullets.** It points to `refusal-spec.md` ("per that spec"), which the diff also changes. The two documents define "critical" differently from `PATTERN-test-speed` (F2).
  - `cmd/lym/norecoverydeny_test.go` reads only the denied-recovery half of this entry. Covered.
  - The references under `docs/research/...` are past run records and are not affected.
- **`pattern/PATTERN-test-speed.md` test economy.**
  - The unchanged bullet "A redundant test is a finding exactly as a missing one is" now reads wrongly (F4).
  - `cmd/testtiming/redundancy.go:185`, `docs/benchmarks/running-tests.md:98` and `docs/benchmarks/test-redundancy.md:6` only point at the section. Covered.
  - `contracts/stencils/burler/burler-step-fix.md:58` ("adds a test only when the finding is a coverage gap") agrees with the narrowed definition of coverage gap. Covered.
- **`contracts/specs/refusal-spec.md` Reaching tests.**
  - The class table's "wiring guard … no reaching test" (line 36) agrees. Covered.
  - `loom-block-plan-cards.md:52` and `loom-rubric-plan-review.md:170` cite its exemptions. Covered.
  - Its definition of critical disagrees with the rubrics and `PATTERN-test-speed` (F2).
- **`loom-rubric-code-review.md` Test economy.**
  - `contracts/stencils/rubric_test.go` (`TestLoomRubrics`) checks only markers and rendering, not prose. Covered.
  - Its critical-case finding has no BLOCKING cap, while the patterns say a missing single-case test is never blocking (F3).
  - The `code-tests`, `coverage`, `row-validity` and `test-gaps` lenses in `internal/lenses/template.yaml` still ask for a row per branch. The summary declares this deferral, and board note E13 `lenses-broad-tests` exists. Not a finding.
- **`loom-rubric-plan-review.md` Test economy and Reachability.** The Reachability bullet's next sentence now has the wrong antecedent (F1). `TestLoomRubrics` does not pin the prose. Covered.
- **`loom-rubric-discussion-review.md`.** No reader pins it. Covered.
- **`burler-fix-check-rubric.md`.** No test pins its prose. Its critical definition matches the rubrics'. Covered apart from F2.
- **`harden-rubric-review.md`.** The tests reading it (`internal/loomrecipe/hardenerrecipe_test.go`) are in the stencil-name list and not prose checks. Covered.
- **`loom-block-plan-cards.md`.** It matches the Plan-Review Reachability bullet. The exemption sentence after it is now ambiguous (F5).
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is needed or present. Covered.

**Findings**

- **F1 — MEDIUM, consistency.** `contracts/stencils/loom/loom-rubric-plan-review.md:166-168`. The diff places "A card that names no test reaching the refusal is no finding, unless …" right before the unchanged "So is one whose named input an upstream check rejects; the finding names that upstream check." "So is" used to follow "is a finding"; it now follows "is no finding". That turns a rule the entry did not ask to change into a contradiction ("Stencil wording"). The fix is to restore the antecedent, e.g. "A card whose named input an upstream check rejects is a finding too", placed before the no-test sentence. Evidence: diff `005-contracts-stencils-loom.diff:97-101`.
- **F2 — MEDIUM, consistency.** "Critical" is defined in two ways across the rule documents.
  - `refusal-spec.md:45`: "a correctness halt whose miss would land wrong code, lose data or corrupt a record or run state".
  - `PATTERN-test-speed.md:290`, `loom-rubric-code-review.md:142`, `loom-rubric-plan-review.md:169`, `loom-rubric-discussion-review.md:29` and `burler-fix-check-rubric.md`: the same list plus "or lets a refused step through".
  - `PATTERN-refusal-way-forward.md:11` defers to the spec, so a refusal is critical under one document and not under another.
  - With the added clause, every refusal is critical, since a broken refusal lets its refused step through. That brings back the per-refusal test the entry removes, such as `risk-tier-by-paths` F18.
  - The fix is one definition, without "lets a refused step through", stated in `PATTERN-test-speed`, with the others matching it.
- **F3 — MEDIUM, consistency.** The patterns and the rubrics disagree on whether a missing test can block.
  - `PATTERN-test-speed.md:292` says a missing single-case test "is never a blocking review finding", even for a critical case. `refusal-spec.md:48` and `PATTERN-refusal-way-forward.md:12` say an unreached refusal is never blocking.
  - `loom-rubric-code-review.md:153-156` makes the critical-case missing test a finding with no severity cap, and states "never BLOCKING" only for the other cases.
  - `loom-rubric-plan-review.md:166-169` and `loom-rubric-discussion-review.md:26-29` likewise lift the never-BLOCKING with "unless".
  - A reviewer following the rubric can block on what the pattern says never blocks. The fix is to cap the critical-case finding below BLOCKING in each rubric, or to word the patterns to match.
- **F4 — LOW, consistency.** `pattern/PATTERN-test-speed.md:312`. The unchanged "A redundant test is a finding exactly as a missing one is" still implies that a missing test is a finding in general. That contradicts lines 292-293 two bullets up. The fix is "A redundant test is a finding, as a missing test for a critical case is."
- **F5 — NIT, consistency.** `contracts/stencils/loom/loom-block-plan-cards.md:51`. "A propagated raw I/O error … is exempt." now follows a sentence about which refusals need a test, so what it is exempt from is unclear: the named input, or the test. The fix is to name both, e.g. "needs no named input or test".

I created no throwaway repository.

Tool calls:
1. `contracts/stencils/rubric_test.go` lines 30–80 and grep of `CLAUDE.md`, `docs/overview.md`, `plugins`, orchrole, darn, drift, burler and twill. My context lacked whether the rubric test pins prose and the remaining per-case wording outside the first search.
2. Grep of stencils, specs, skills and orchrole for regression-test or edge-case asks, and `lym board list`. My context lacked the remaining edge-case wording and whether the lens follow-up the summary claims exists (E13).
