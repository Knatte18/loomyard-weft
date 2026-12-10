```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines they touch.

**Per change, the set found:**

- **Removed `newParentFixture`, renamed `TestParentPush_FlowOverOneHub`:** the only other `newParentFixture` is `internal/shedadapters`' own helper. No doc, fixture or ratchet names the old test. Covered.
- **`runpusher.DecideParentPushRead` and `StandingFailedPush`:** callers are `parentPushState` and `parentFailedPushWayForward`. `runpusher/doc.go` is updated. `landingdeps.go:198-205` (`OwedPushWayForward`) goes through `parentFailedPushWayForward` unchanged. Covered.
- **`loomcore` risk budget functions:** caller `withRiskBudget`, whose doc comment still lists the same refusals. The cut asserts in `riskbudget_integration_test.go` are replaced by rows with the exact strings in `loomcore/riskbudget_test.go`. Covered.
- **`loomcore.RedFirstLiftPassesClosedScope`:** caller `decision.go:1094`. The "at each call" property in `entrylabels_integration_test.go` still holds (no entry, then `bug`). Covered.
- **`loomcore.ClassifyTreeScope` and `TreeScopedCommand`:** caller `darnTreeScope`. The cut empty-diff step's rule is held by `darnengine` `TestTreeScopedTargets` "an empty path list is scoped with no targets" plus the loomcore row. Covered.
- **`loomcore.ClassifySubjectPath`, `PlanSubjectFiles` and `PlanOverviewFile`:** callers `documentSubject` and `hashPlanDirectory`. Against `PATTERN-code-conventions` (one named constant) and `PATTERN-sole-parsers`, it is **not covered**: finding 1.
- **Docs (`README.md` entry, `report.md` preamble):** figures match `_lym/landing/summary.md`. The rule claim is **not covered**: finding 3.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range. Claims in 5ca6444 and 3241a83 are **not covered**: findings 2 and 3.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings:**

1. **BLOCKING · design · `internal/loomcore/subjectpath.go:13-16`.** The diff declares a second exported `PlanOverviewFile = "00-overview.md"` beside `runplan.PlanOverviewFile` (`internal/runplan/fingerprint.go:26`). It also re-declares the card file regex that `planparser` already holds (`internal/planparser/restore.go:25`, `journalCardFileRe`, the same pattern). That breaks `PATTERN-code-conventions`' "one named constant, declared once" (`pattern/PATTERN-code-conventions.md:11`), and puts plan-format knowledge outside `planparser`, against `PATTERN-sole-parsers` (`pattern/PATTERN-sole-parsers.md:41`). The duplicate already existed unexported in loomcli at base (`subjects.go:39-40` at `33f8dbaa3`), but this diff writes the new exported declaration. Fix: have `PlanSubjectFiles` take the overview name, and the card match, from its caller (`runplan.PlanOverviewFile`, a planparser predicate), the way `RedFirstLiftPassesClosedScope` takes `bugLabel`. Then delete the loomcore constant and regex.
2. **MEDIUM · consistency · commit 5ca644427 message.** It claims "Three scenarios go, since `internal/runpusher`'s `TestDecideParentPush` and `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` hold their decisions". Two of those decisions have no tier0 row:
   - the push held back while the parent is owned elsewhere is decided inline in `pushParent` (`internal/runpusher/parent.go`, `if parentOwner != ""` before `decideParentPush`), and only its message is pinned (`parent_decide_test.go:115-137`);
   - the skip that keeps a removed pair's dropped landing from being recorded again is `prepareParent`'s `entry.Dropped[run] != ""` (`parent.go:189`), and no test references `Dropped`.

   `_lym/landing/summary.md` "To check by hand" concedes the second. The handler owns the scope side of this; this finding is the claim in the commit message.
3. **LOW · consistency · `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:11`, and commit 3241a83 message.** Both say four rules were "held only by hub tests" (the commit says "tested only through a hub"). The subject path classification was already tier0-tested by `TestDocumentSubject` (`internal/loomcli/subjects_test.go:57-117`), as `_lym/landing/summary.md:49-50` states. Fix: say three rules were hub-only and the fourth moved with tier0 rows.

**Tool calls:**
1. Grepped for references to the removed or renamed symbols and read `loomcore/doc.go`, because callers and docs outside the diff were not in my context.
2. Grepped `PATTERN-sole-parsers` for plan entries and grepped for other `00-overview.md` constants, to find duplicates of the moved constant.
3. Grepped for constant definitions and card regexes, read the base `subjects.go`, and read the `PATTERN-code-conventions` rule, to confirm the duplicate and that it existed before this diff.

I created no throwaway repositories.
