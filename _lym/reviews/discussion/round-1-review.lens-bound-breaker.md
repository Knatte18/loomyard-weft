```yaml
lens: bound-breaker
outcome: reported
```

**Bound-breaker lens: the record's bounds, guarantees and claims about existing code**

Claims attacked:
- D2 planglyph precedence ("a captured git failure outranks quarry's answer… a quarry error alone is wrapped in `ErrQuarryUnavailable`"): **held** for `Delta` (`internal/planglyph/delta.go:41-47`). **Broken** in scope: `EncloseAt` has the same precedence and D2 leaves it out.
- D2 planglyph criterion row "git failed and quarry answered… yields a plain error": **broken**. The phrase does not say the git failure must stay matchable, but today's error wraps it and a kept test asserts that.
- D2 burlerengine "pure function over [the shuttle's classified outcome and the gate's answer]": **broken**. The result also turns on a fork audit and on review-file reads, interleaved in a fixed order.
- D3 "the `TestMain` branch that serves the kept cross-process test's re-exec stays": **held** (`testmain_test.go` `ExpireParentAskAnchorEnv`; `parentreview_integration_test.go:35` `execkit.Command(os.Args[0])`).
- D4 "`internal/planglyph`, `tier1`: the eight tests become two": **held**. There are 2 + 1 + 5 tier1 tests (delta, encloseat, glyphchain).
- D4 "`builderCallCap`… so the cap test fails on one more": **held**. The guard fails only when total &gt; limit (`internal/testkit/scankit/buildercalls.go:90`), so a cap equal to the count fails on one more.
- D4 "`lintfamily`… shares no hub shape": **held**. It runs over plain `git init` repositories (`lintfamily_integration_test.go:62,301`).
- D5 kept guards and `TestValidate_GoldenFixture_ZeroFindings`: **held**. All seven guard files exist, and `pattern/PATTERN-sole-parsers.md:72` names the test.
- D6 "the cost figure is the one that call measured": **broken** when the call is carried.
- D6 premise that a test-cache hit skips the measurement: **held as harmless**. Tier commands run with `-count=1` (`internal/gatecli/doc.go:676`).
- D6 "A package that holds no `tier1` test… is stated as having no `tier1` test": **broken against the record's own snapshot**, which writes 0 for such packages.
- D8 allowlist claim (`cmd/lym/tiersleep_test.go` keyed on `internal/loomcli/validateprogress_test.go`): **held** (`cmd/lym/tiersleep_test.go:21`).
- Constraint `PATTERN-leaf-packages` and the tier0 rows that start no process: **held**. Nothing in the record breaks them.

**Findings**

1. **MEDIUM · design · `_lym/discussion/decision-record.md` D6 (and its Review criterion).** D6 takes each cost from the `package_costs` entry of "the run's own whole-package `tier1` gate call", but never asks for `--no-carry`.
   - Counterexample: the last card's batch gate has already run `tier1` green over the final tree. The run's "last such call" over the same tree is then carried, starts no test binary, and writes no `package_costs` entry. D6's matching rule finds no entry, and the record names no way forward.
   - The "before" call over the merge-base tree can be carried the same way.
   - The record names no evidence that the call reached the tests, such as a non-zero `processes` count or an uncarried tier line.
   - Evidence: `lym gate test --help`, which says "--no-carry run every tier of the call even where its last green run covers the unchanged tree"; `internal/gatecli/counters.go:296,336` (a package with no test binary run is left out of the cost).

2. **MEDIUM · design · decision-record.md D2, burlerengine bullet.** "burler's mapping from the shuttle's classified outcome and the gate's answer to a review or fix result becomes a pure function over those values" does not match the code:
   - `concludeFix` checks the twill fork audit (`auditFixRound`) before the gate. An audit error outranks a failed gate, and `acceptedReview` reads and digests the review file only on a passing or absent gate (`internal/burlerengine/fix.go:373-388`, `fix.go:246-257`).
   - `concludeReview` copies the assist reports (I/O, `keepAssistReports`) before the outcome branch. It then runs `acceptReview`, which does the cluster fork audit and reads the review file (`internal/burlerengine/review.go:292-317`, `handoff.go:41-53`).
   - A function over only the outcome and gate values cannot keep that order and precedence. Keeping them requires facts that say which read is due next, which the record does not state.
   - So D2's Bound ("a candidate whose move would change behaviour… keeps its code") and the "no change of behaviour" Review criterion are both at stake.

3. **LOW · design · decision-record.md D2, planglyph bullet, and the D2 `ErrQuarryUnavailable` criterion.**
   - D2 names "the classification of a git run and of `Delta`'s answer". `EncloseAt` holds the identical captured-failure precedence, plus a length guard (`internal/planglyph/repo.go:199-213`), and `internal/failuretrace/trace.go:359,365` calls both.
   - Extracting only `Delta`'s precedence leaves a second inline copy of the same rule with no table row.
   - The criterion "a row where git failed and quarry answered, which yields a plain error" does not require the git failure to stay matchable with `errors.Is`/`errors.As`. Today it is wrapped with `%w` (`delta.go:42`, `repo.go:206`), and `TestGitThatGivesNoAnswerIsNoQuarryOutage` asserts `exec.ErrNotFound` and `*gitexec.GitError` through it (`delta_integration_test.go`, the `notStarted`/`killed` matchers).
   - An extraction that returns a new error meets the criterion and breaks those callers' matching.

4. **LOW · consistency · decision-record.md Constraints, snapshot table.** The table gives `planparser`, `loomrecipe` and `loomengine` `tier1` git calls and processes of 0. It sources them from "the newest `tier1` row of `lym gate report`'s `package_costs`", but those packages hold no `tier1` test and start no binary in a `tier1` call. D6 itself says such a package "is stated as having no `tier1` test". The snapshot's 0s are therefore not figures that source measured.
   - Evidence: my grep of `tiergate.Require(t, [1-5])` found no file in these three packages; PATTERN-test-speed's `{test_targets}` rule.

**Tool calls**
- Read `internal/planglyph/repo.go` 180-215, the production callers of `planglyph.Delta`/`EncloseAt`, `internal/burlerengine/testmain_test.go` and the re-exec line in `parentreview_integration_test.go`. My context lacked `EncloseAt`'s body, the callers one hop out, and the TestMain branch D3 claims.
- Grepped gatecli for cached-result handling and `-count=1`, plus the bodies of burlerengine's `keepAssistReports`, `auditFixRound`, `acceptedReview` and `acceptReview`. My context lacked how cost recording treats cache hits and carried calls, and what burler's conclude steps read.

No throwaway repositories created.
