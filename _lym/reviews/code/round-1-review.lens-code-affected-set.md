```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what else reads, asserts or describes it, and report anything the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. **Old test functions deleted or renamed** (`TestHealthyHub`, `TestCheck_NotAGitRepo`, `TestCheckResolved_Failures`, `TestCheckResolved_LymOwnStateIsExempt`, `TestCheckResolved_MissingOptionalJunctionIsAJunctionFault`, `TestResolveMode`).
   - Go code outside the file names none of them.
   - `docs/benchmarks/test-redundancy.md:2039-2048` and `docs/research/speed/test-time-measure-2026-11-27/report.md:213` still name them. Both are generated measurement reports of a past run. The prose rule exempts measurement reports, so they are not a finding.
   - `docs/research/loom/plan-split/...` matched the search too, but it is a past research study with no preflight test symbol in it that matters. Not a finding.
   - Covered.
2. **Helpers removed, added or changed** (`setupFixture`; `replaceJunction` replaced by `breakJunction`; `writeUntracked` now returns a restore function; new `rename`, `modifyReadme`, `divergeCodeBranch`, `assertCheckResolved`, `failureRows`, `assertLymOwnStateIsExempt`).
   - All are local to `package preflight_test`. No other file of `internal/preflight` uses them.
   - Covered.
3. **The package's top-level test count drops** (6 integration tests plus `TestReport_AddFailure` before; 3 plus 1 after).
   - The rule is `pattern/PATTERN-test-speed.md`, "A package holds to its test count", lines 410-430. It bounds only rises, and this change adds no new test where one already covers the area: `TestCheckResolved_LymOwnStateIsExemptBelowASubpathAnchor` and `TestOutsideAHub` are both made from tests that existed before.
   - Covered.
4. **Steps that share one fixture are not parallel.**
   - The rule is `pattern/PATTERN-test-speed.md:290`, which allows this for a shared fixture. scribe's Go testing rule wants a comment saying why a test is not parallel; `TestHub`'s doc comment says it ("the test is parallel as a whole and no step is").
   - Covered.
5. **The package's cost figures change.**
   - The rule is `pattern/PATTERN-test-speed.md:405-408`: a task that makes tests cheaper states its aim and result in counts from `lym gate report` `package_costs`. The change description does.
   - `docs/benchmarks/test-package-cost-ranking.md:74` still shows 320/320. It is a measurement report, so it is exempt.
   - Covered.
6. **Test-isolation rules.**
   - `PATTERN-test-isolation` requires hub fixtures via `hubforge`; the tests still use `hubforge.CopyHub`. `tiergate.Require(t, 1)` is kept on every top-level test.
   - Covered.
7. **Production code.** The diff changes none, so nothing downstream is affected. Covered.
8. **PATTERN changes declared.** The directive declares none, and the diff touches neither `PATTERN.md` nor `pattern/`. Nothing to land.
9. **Commit messages and trailers.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the change is a test refactor that loosens no assertion. The fix commit's message names the `nested` to `mode-probe` path clash, and that matches the diff between `facee20` and `259cb1b`.

**Findings:** none.

**Tool calls**
1. Grepped the repository for the deleted test and helper names in other files: my context held no search outside the target file.
2. Read the grep's saved output and `docs/benchmarks/test-redundancy.md` around the preflight section: to tell whether the matching documents are generated measurement reports.
3. Grepped `pattern/PATTERN-test-speed.md` and `pattern/PATTERN-test-isolation.md` for fold, flow and shared-fixture rules, plus the preflight row of `docs/benchmarks/test-package-cost-ranking.md`: those background files were not in my context.
4. Read the section list and the test-count and test-economy sections of `pattern/PATTERN-test-speed.md`: to check the test-count rule against the drop in top-level tests.

I created no throwaway repository.
