```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each rule branch the diff adds or changes against a concrete input to see whether it gives the result the board entry asks for. The diff changes no Go code, so each "branch" is a decision rule in a stencil, spec or pattern.

**List (each rule branch, the case I ran, and whether it is correct):**

1. **`PATTERN-test-speed` "Critical means … lets a refused step through"** (`pattern/PATTERN-test-speed.md:290`).
   - Case: a new loom refusal R with no test of its own, as in the board's F18 (two refusals without a message test).
   - A broken R lets the step it refuses through, so R counts as critical, so R gets a test of its own.
   - Not correct: every refusal and guard is critical under this definition. That brings back the one-test-per-refusal rule the entry removes.
2. **Code-Review rubric Test economy, last bullet** (`contracts/stencils/loom/loom-rubric-code-review.md:153-156`).
   - Case: the diff adds refusal R with no reaching test.
   - Under row 1's definition R is critical, so the bullet raises a finding. The rubric puts no cap on its severity, so the finding can be BLOCKING.
   - Not correct: this reproduces F18, and it contradicts `PATTERN-test-speed.md:292`, which says such a finding is never blocking.
3. **Code-Review rubric, "any other … no finding, never BLOCKING"** (`:156`).
   - Case: a non-critical key with no test. Result: no finding. Correct.
4. **Plan-Review "Reachability of a prescribed refusal"** (`contracts/stencils/loom/loom-rubric-plan-review.md:166-169`).
   - Case: a card names a reaching input that an upstream check rejects.
   - The sentence before "So is one whose named input an upstream check rejects" now reads "A card that names no test … is no finding … one broad test may reach many refusals." So "So is" now points back to "is no finding".
   - Not correct as written: the rule's verdict is ambiguous or flipped. Only the trailing "the finding names that upstream check" hints that it is still a finding. The entry never asked to change this rule.
5. **Plan-Review Test economy** (`loom-rubric-plan-review.md:91-99`).
   - Case: a card plans one row per refusal, 5 rows, where one broad test could reach them all. Result: a finding naming the broad test. Correct.
   - Case: a card plans no test for refusal R. Result: no finding unless R is critical, and with row 1's definition R is always critical. Not correct, for the same root cause as row 1.
6. **`refusal-spec.md` Reaching tests** (`contracts/specs/refusal-spec.md:43-49`).
   - Case: refusal R that halts because a missing record would otherwise be overwritten. Critical here means "a correctness halt whose miss would land wrong code, lose data or corrupt a record or run state", so R gets its own test. Consistent with itself.
   - Case: a refusal that has no reaching test. Line 48 says this "is never a blocking review finding", without exception. Code-Review allows BLOCKING for a critical one (row 2), so the two files disagree.
   - This file's definition of critical leaves out "lets a refused step through", which every other file includes. The same refusal is non-critical here and critical in the rubrics.
7. **`PATTERN-refusal-way-forward` bullets** (`pattern/PATTERN-refusal-way-forward.md:9-12`).
   - Case: a new refusal no test reaches. Result: never a blocking finding, with critical deferring to the spec. Consistent with the spec, inconsistent with the rubrics (rows 2 and 6).
8. **`loom-block-plan-cards.md`** (`:48-53`).
   - Case: a card prescribing a refusal on an I/O error path.
   - "A propagated raw I/O error … is exempt." After the edit, the sentence before it says no refusal needs a test of its own, so it is unclear what the error is exempt from. It reads as an exemption from naming the input.
   - Mostly correct; LOW at most.
9. **`burler-fix-check-rubric.md`** (`:22-26`).
   - Case: a fix that merges 3 narrow tests into one broad test which still catches a critical case. Result: no finding. Correct.
   - Case: a fix adds no test for a non-critical refusal. Result: no finding. Correct, but the same critical-definition issue applies, because the clause "lets a refused step through" is here too.
10. **`harden-rubric-review.md`** (`:111-114`, `:126`).
    - Case: the drive finds a fault F. Result: the fix carries a regression test, as a row where one fits. Correct.
    - Case: the drive finds no fault, and a case has no test. Result: no finding. Correct.
11. **`loom-rubric-discussion-review.md`** (`:26-30`, `:60-63`).
    - Case: the record asks for one test per refusal. Result: a finding. Correct.
    - Case: the record asks for no test for a refusal. Result: not deficient unless critical. The critical-definition issue applies here too.
12. **`PATTERN-test-speed` "A redundant test is a finding exactly as a missing one is"** (`:312`).
    - Case: a missing test for a non-critical case. Line 293 says this is no finding. Line 312 still says "exactly as a missing one is", which implies missing tests are findings. The two lines are inconsistent; LOW.

**Findings:**

- **F1 — BLOCKING, design.**
  - Location: `pattern/PATTERN-test-speed.md:290`, and the same clause in `loom-rubric-code-review.md:142`, `loom-rubric-plan-review.md:89`, `loom-rubric-discussion-review.md:29` and `burler-fix-check-rubric.md:24`.
  - Summary: defining critical to include "lets a refused step through" makes every refusal and guard critical. Each therefore needs its own test, and a missing one is again a finding. This restores the per-refusal test rule (the F18 case) that the board entry removes.
  - Evidence: board `## Idea`, "no rule asks for a test per refusal, branch or key".
- **F2 — MEDIUM, consistency.**
  - Location: `contracts/stencils/loom/loom-rubric-code-review.md:153-156` against `pattern/PATTERN-test-speed.md:292` and `contracts/specs/refusal-spec.md:48`.
  - Summary: the patterns and spec say a missing test for a single case, or an unreached refusal, is never blocking. The Code-Review rubric's critical-case bullet sets no severity cap, so it can be BLOCKING.
- **F3 — MEDIUM, design.**
  - Location: `contracts/stencils/loom/loom-rubric-plan-review.md:166-169`.
  - Summary: the inserted "is no finding" sentence becomes the antecedent of "So is one whose named input an upstream check rejects". That turns an unchanged finding rule into an apparent non-finding.
- **F4 — LOW, consistency.**
  - Location: `contracts/specs/refusal-spec.md:46`.
  - Summary: this file's definition of critical leaves out "lets a refused step through", which the patterns and rubrics include. The same refusal is critical under one file and not under the other.
- **F5 — LOW, consistency.**
  - Location: `pattern/PATTERN-test-speed.md:312`.
  - Summary: "A redundant test is a finding exactly as a missing one is" contradicts line 293, under which a missing test is usually no finding.
- **F6 — NIT, consistency.**
  - Location: `contracts/stencils/loom/loom-block-plan-cards.md:51`.
  - Summary: after the edit, it is unclear what a raw I/O error "is exempt" from.

Tool calls: none. Every file and line cited above was already in the inherited context. I created no throwaway repositories.
