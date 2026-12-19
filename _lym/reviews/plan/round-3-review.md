---
verdict: APPROVED
prior:
  - id: F12
    status: resolved
    answer: "Card 7 now adds the removed green case's writeTest call to the kept per-package case; read against redfirst.go, one group from testsByPackage would exit 1 instead of the green code."
---

# Plan review, round 3

**APPROVED does not clear Weaver's refusal of batch 01.**
The plan conflict below is real and unfixed.
The round check rejected it as a finding, because it sits on card 8, which this round did not change,
and no changed line causes it.

## Notes for the parent

- **Plan conflict: card 8's Uses refs are ambiguous.**
  `.lym/implementer/plan-conflict.md` lists five blocking `glyph-ambiguous` findings on `_lym/plan/08-narrow-tier1-steps.md`,
  for `verifyCard`, `newStrayRepo`, `strayRequest`, `strayRun` and `writeTierModule`.
  The tree holds card 1's move half done:
  `internal/gatecli/rig_test.go` is new and untracked, while the old test files still declare the same names.
  A dry run of the plan gate on the current plan reports the same five, so the next begin should refuse again.
- **Fix for card 8, not applied.**
  Replace the six bullets under its `**Uses:**` (the five names above and `standaloneWorktree`)
  with the one bullet `internal/gatecli/rig_test.go`.
  Checked with `lym loom validate-plan --overlay`: the five findings go and no new blocking finding appears.
- **Card 1 also fails the plan gate on this tree.**
  With the card 8 fix overlaid, the dry run still reports blocking findings on card 1:
  10 `glyph-ambiguous`, 30 `redundant-file-target` and 3 `create-already-exists`.
  They come from the same half-done move, and `plan-conflict.md` does not list them.
  Unverified: whether the next begin skips them for the in-flight card.
  If it does not, finishing or resetting the half-done move is needed, and an edit to card 8 is not enough.
- **Card 10 drops the only check of one behavior.**
  The removed shortage row of `fallbackCases` is the only test that a shortage in the local rerun after a farm attempt reaches `runEnd.shortage`.
  `markRerun` (`internal/gatecli/farmroute.go:570`) sets it.
  `TestFarmRerunCause` holds only the decision to rerun, `TestRetryTier` covers `retryTier` and not `markRerun`,
  and the kept crash rows expect no shortage.
  This falls short of D2's condition that a row goes only when a `tier0` row holds its decision.
  Keeping the row would close it.
  It is at most MEDIUM on a card this round did not change, so this round admits no finding.

## Focus answers

1. **Card 7: not a defect.**
   The refusal, unjudged and no-test cases need no `calc` test file.
   The per-package case now writes `TestTwoIsTwo` itself, and the two cases after it inherit that file.
   The embedded-file case writes its own `spec` files.
   With one group from `testsByPackage`, the unchanged `other.TestTwoIsTwo` runs and fails, `judgeRedFirst` names no changed test, and the verb exits 1, so the case fails.
2. **Card 3: not a defect.**
   `TestNarrowedLine` still checks the line's text, and `TestGuardStepArgs` checks that the caller's `-run` precedes the guard's own.
   No remaining test checks that `markedScope` prints the line (`internal/gatecli/only.go:125`):
   `TestMarkedScope_TakesATargetFromTheWorktreeRoot` reaches that branch but asserts only the guards.
   It is one notice line, which the test-economy rule does not require a test for.
   The card drops the step as a stated removal, not to meet its ceiling.
3. **Card 10: the check is lost.**
   No remaining or planned test that I found checks it; the last note above gives the detail.

No test was run: the `gatecli` test files hold duplicate declarations from the half-done move.
The focus answers rest on reading the code.
