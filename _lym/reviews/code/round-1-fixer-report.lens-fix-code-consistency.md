```yaml
lens: fix-code-consistency
outcome: reported
```

Task: lens `fix-code-consistency`, checking the fix change set against its siblings and the sets the findings cover.

Findings with their set left unchecked: none.

1. **LOW**: `_lym/landing/summary.md:21`, stale after F1.
   - Summary: the change description names a test the fix removed.
   - Evidence: it says "`TestDecideParentPush` and `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` hold their decisions". `internal/runpusher/parent_decide_test.go` replaced the second with `TestHoldWholeParentPush`.

2. **LOW**: `_lym/landing/summary.md:83`, stale after F1.
   - Summary: it still calls the dropped-run rule untested and its loss accepted.
   - Evidence: "The removed pair whose dropped landing is not recorded again had no other test, and that loss is accepted." `TestLandingAccounted/ADroppedRunIsAccountedFor` now holds the rule. Only the real-git wiring is unproven.
   - Lines 25-27 also list `internal/runpusher`'s new functions without `holdWholeParentPush` and `landingAccounted`.

3. **LOW**: `_lym/landing/summary.md:6-7`, the twin of F4 left as it was.
   - Summary: it carries the same overstatement F4 corrected in the two research docs.
   - Evidence: "It also moves the rules that only hub tests held into pure functions ... four `lym loom` verb rules go to `internal/loomcore`." Lines 49-50 say `TestDocumentSubject` already covered one of the four.

4. **LOW**: `_lym/landing/summary.md:32`, stale after F2.
   - Summary: it says `subjectpath.go` decides which plan files are hashed.
   - Evidence: `PlanSubjectFiles` now takes the predicate and only filters and sorts by it. The rule is in the newly exported `planparser.IsTopLevelPlanFile`, which the description does not mention.

Any edit to the description needs `lym loom validate-description` afterwards.

The code sets agree:
- No caller of the old `PlanSubjectFiles` signature or of `loomcore.PlanOverviewFile` remains.
- No other copy of the recorded-or-dropped skip needs `landingAccounted`. `targetreads.go` checks only `Dropped`, where no landing stands.

Outside this change: `internal/planparser/join.go:48` (`^\d+-.+\.md$`) already differs from the card pattern in `restore.go` on names with spaces.

Tool calls (6):
- `grep` for plan-file patterns and old symbol names: my context had no post-edit search for remaining copies.
- `grep` over `docs` and `_lym/landing` for hub-only claims: the output was too large to be usable, and my context held no such search.
- `sed` on `targetreads.go`: its `Dropped` lookup had not been read.
- `grep -o` over `_lym/landing`: it failed on pattern complexity.
- `grep` over `_lym/landing`: the retry of that search.
- `Read` of `_lym/landing/summary.md`: it had never been read.

No throwaway repositories were created.
