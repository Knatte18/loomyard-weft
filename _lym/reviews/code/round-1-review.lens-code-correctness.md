```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed Go functions and branches.

**Functions and branches, the case I ran, and whether it is correct**

- **`redeferredCarriedDetail`, `round < 2` guard.** Case: round 1. It returns `""` before any read, and round 1 cannot carry anyway (`checkNoRoundContext` refuses `carries`). Correct.
- **`redeferredCarriedDetail`, current round unreadable or nothing deferred.** Case: round 2 with the review file missing. `deferredReviewFindings` errors, so it returns `""` and the round falls through to the CONTINUE→Stuck path. That matches the doc ("settles as it would without this check"). Case: round 2 with no fixer report. The function gets `nil, nil` and returns `""`. Correct.
- **`redeferredCarriedDetail`, previous round's review unreadable.** Case: round 1's review deleted. It returns `""` with no warning, so the round settles as before. This is documented, and `stalemated` handles its own read failures the same way. Correct as designed.
- **`redeferredCarriedDetail`, identity match.** Case: round-2 F3 `carries: F1`, where round 1's F1 was deferred. `carries` names an id from the round before (`roundCheck.earlier` holds that round's findings only), and `deferredBefore` is keyed by round-1 finding ids. So a finding is matched on its own previous identity and never on a same-numbered id from another round. Correct.
- **`redeferredCarriedDetail`, finding changed between rounds.** Case: BLOCKING in round 1, lowered to LOW in round 2 and deferred in both. `gating` is false and nothing escalates, which matches "Only MEDIUM and BLOCKING". Case: severity raised. `carriedFinding` refuses that at review time. Correct.
- **`redeferredCarriedDetail`, finding fixed in round 1 and carried open in round 2.** Case: round 1's disposition is `fixed`, so it is absent from `deferredBefore` and nothing escalates. Correct.
- **`redeferredCarriedDetail`, stale or engine-written previous report.** Case: round 1's report is older than its review, or has `spawned: false`. It defers nothing, so nothing escalates. Correct.
- **`redeferredCarriedDetail`, several findings.** Case: F1 and F2 both carried and deferred again. The detail joins them with `; ` in review order. Correct.
- **`settleUndecided`, new branch, first call.** Case: window closed, no escalation record, `readErr == nil`, a re-deferred finding present. It reaches `escalateWith(stalemate, detail, unreadable=false)`, which writes the record, calls `ensureFocus(round+1)` and returns Awaiting. The `OnHalt` seam is not called for stalemate, the same as the existing stalemate path. Correct.
- **`settleUndecided`, replay after the escalation.** Case: re-call with the round-2 stalemate record present. `stalemated()` returns true from the record and `escalate` returns the recorded Awaiting, so the new branch is skipped (`escalated` is true). Correct.
- **`settleUndecided`, record holding another cause.** Case: the round already has a `decision` escalation. `stalemated` is false and `!escalated` blocks the new branch, so the existing paths settle the round. Correct.
- **`settleUndecided`, unreadable record.** Case: `readErr != nil`. The new branch is skipped and the existing CIRCLING/window or Stuck path applies, unchanged from the base. Correct.
- **`settleUndecided`, window open.** Case: `Bounces = spentBounces`. The new branch is skipped and `softCapRule` settles the round, as the doc states. Correct.
- **`settleUndecided`, CIRCLING verdict below the window.** Case: CIRCLING with a re-deferred finding. It escalates as `stalemate` rather than `circling`. The orch role and the arbiter rule stalemate as circling, so the outcome is equivalent. Correct.
- **`settleUndecided`, continue recorded on the stalemate round.** Case: the parent continues round 2. `settleUnconverged` acts on the decision before `settleUndecided`, so the new check does not re-fire on round 2. Round 3 is judged afresh. Correct.
- **`deferredBlockingFindings` refactor.** Case: a review with one BLOCKING and one MEDIUM finding, both deferred. Only the BLOCKING one is returned, with ID, Summary and Reason as before, in the same order. Case: review unreadable. The error propagates as before. Behaviour is the same as the base. Correct.
- **`deferredReviewFindings`.** Case: the report defers an id the review does not hold. It is ignored because the loop runs over the review's findings. Correct.

**Findings:** none. Every case above gives the documented result. No error is swallowed outside the documented "settles as without this check" paths, and no failure path leaves state inconsistent.

Tool calls: none. Throwaway repositories created: none.
