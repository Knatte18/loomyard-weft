```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines they touch.

**Per change, the set I found and whether it is covered:**

1. **`gateslot.TierRunFailures`** now lists a leaked-process package as `tierN <pkg>, failed outside any test`.
   - Its one production caller is `internal/landingshed/verifygate.go:426` (`rerunTestFailure`). That function serves both the Finalize gate and the batch chain gate (`finalize_batch.go:327`, whose `onFlakyPass` only logs). Covered.
   - `fz.flakySection` (`finalize.go:191-209`) now carries a package entry. `loom-final-summary-spec.md:84-85` describes the section as "each failure of its landing gate that passed when run once more on the same head", which still holds. Covered.
   - `PATTERN-gate-slot.md:138-140` says a failure "whose report lists tier and guard runs alone reruns once". A leak line sits under a tier run, so this still holds. Covered.
   - Its doc comment is updated in the diff. Covered.
2. **`gateslot.RerunTargets`** is new and called only from `verifygate.go:431`. `FailedTests` behaves as before. Covered.
   - Its callers `loomshed/verifygate.go:252` (`namedFailures`) and the darn-form doc at `loomshed/verifygate.go:77-81` ("a failure outside any test keep nothing") are unaffected and stay true.
3. **`gateslot.FailedTestsCall`** gains whole-package calls.
   - Callers are `loomshed/verifygate.go:215` (named tests only, so its output is byte-identical) and `landingshed/verifygate.go:432`. Covered.
   - Its doc comment gains the sentence about whole packages. The `PATTERN-gate-slot.md:117-119` text ("renders that call from the report") still holds. Covered.
   - `uniqueSorted` became generic; its callers are all within `tiers.go`. Covered.
4. **`gateslot.IsLeakedProcessLine`** and its constants duplicate the format printed at `tmuxkit.go:194`.
   - A contract assertion in `tmuxkit_integration_linux_test.go:134` binds the two copies. The other copy of the format, in that test file at line 183 (`leftFinding`), is a test fixture that `IsLeakedProcessLine` also matches. Covered.
5. **The `endSpent` halt string:** the `fixer commits` clause is now dropped when the range is empty, and "none" is no longer rendered.
   - Asserting tests: `finalize_gate_test.go:767` and `:810` expect non-empty ranges `t2..f1` and `t2..f2`, which are unchanged. The new subtest is at `:816-837`.
   - `shedverbs/status_test.go:578` holds a literal fixture prefix that never goes through `endSpent`, so it is unaffected.
   - No production code parses "fixer commits"; my search of `internal` found only the writers. No stencil or spec quotes it. Covered.
6. **`spentGate.causeAndWayForward`** gains the `repairedEarlier` wording.
   - `fixerrun_test.go:320` asserts "the landing gate still fails" on the `runFixer` spent path, which leaves `repairedEarlier` false. Still passes as worded.
   - Parent-Align's spent halt (`parentalign.go:416`) builds a `spentGate` with `repairedEarlier` false, so its wording is unchanged. Covered.
7. **Docs:**
   - `landingshed/doc.go` gains new paragraphs, and no older paragraph states that a failure outside any test is never rerun, so none is left stale.
   - The `gateAndFix` and `endSpent` doc comments are updated.
   - `FixerAttempts.Judged` (`fixerattempts.go:42-45`) keeps its meaning, and its record shape is unchanged. Covered.
8. **Commit messages:** both behaviour commits carry a `Root-Cause:` trailer naming the defect. There is no `Pattern-Departure:` and no `Loosened-Check:`. The `tmuxkit` test kept its pid/cwd/argv assertion, only splitting `want` out. Nothing is loosened.
9. **Declared PATTERN changes:** the directive declares none, so there is nothing to land.

**Findings:** none. I found no member of the affected set that the diff leaves wrong.

**Tool calls:**
- Grep of tests, docs and specs for "fixer commits", "still fails", "outside any test" and "same head": the manifest lacked the test assertions and spec readers of the changed strings.
- Grep of the final-summary spec and `gateslot/doc.go`: the manifest lacked the spec's flaky-section text and `gateslot`'s package doc.
- Grep of the stencil packages and the spec's lines 80-90: the manifest lacked stencils that might quote the halt or rerun, and the spec's surrounding context.

I created no throwaway repositories.
