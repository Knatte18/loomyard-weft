---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/burlerfix.go:373
    summary: A stale GateRetired mark survives the requires-fans refusal, so the row's next call hands the round on instead of refusing it with the goto way forward
    fix: "In BurlerFixProducer.Call (internal/shedadapters/burlerfix.go), inside the `if unrecorded != nil {` branch and before its `archiveRound()` call, clear the mark with its own write: `if err := updateRoundSnapshot(p.runDir, round, func(rec *roundSnapshot, _ bool) { rec.GateRetired = false }); err != nil { logger.Warn(...) }`, with a Warn message in the style of markGateRetired's, naming that the mark of a round refused for its fans could not be cleared. Keep the clear in the DecisionsRouted write at line 381 as it is. The mark's only writer is markGateRetired in fixedExit's gate-failed branch, and recordRoundStart (internal/shedadapters/burlerreview.go:226-235) keeps an existing snapshot, so the mark reaches a fresh review of the same round number. Of the exits that archive the round ahead of line 381, the refusal is the only one that no earlier clear covers; the live-fixer exits in probeLiveFix follow a fix call that already passed line 381. No test row is needed: the hand-on this path takes leads to a fresh review, the same place the refusal's way forward leads, so its break lands no wrong code and loses no record."
---

### [LOW] A stale gate-retired mark survives the requires-fans refusal

**Location:** `internal/shedadapters/burlerfix.go:373`

**Issue:** After a gate-failed exit marks round N, the Bouncer's fresh review reuses round N.
`recordRoundStart` keeps the existing snapshot (`burlerreview.go:233-235`), so `gate_retired: true` stays on the newly accepted round.
On a row told to require fans whose usage record holds no fan names, `Call` archives the whole round at line 373 and returns the refusal before the clear at line 381 runs.
A resume then finds no accepted review but still finds the mark (`burlerfix.go:342-348`), so it hands on BudgetExempt instead of refusing.
That contradicts `Call`'s doc, "It refuses a round with no accepted review, unless a failed gate retired that round", and the change description's claim that a round retired for any other reason is still refused.
The impact is small, since the hand-on leads to a fresh review, which is where the refusal's way forward leads too.

## Rejected

- code-correctness F2, that a gate failure seen together with a cancellation is never counted against the budget: before this change the same cancel-then-resume path hit the very refusal issue #496 reports. The proposed remedy, writing the mark after the cancel check, would bring that refusal back. The uncounted unit is at most one per operator cancel. The change description's claim that the failure was already counted refers to the budget-halt path, where it holds.
- code-affected-set F1 duplicates code-correctness F1 (same defect, same path) and is merged into the kept F1.
- Holistic, root cause: the `Root-Cause:` trailer names a real defect the diff removes. A budget-capped Stuck at the fix row leaves current_producer on the row (`shedengine/run.go:442-451`), so a resume re-calls a row whose round the gate-failed exit already archived. The new hand-on reproduces the routing that the blocked Stuck would have taken. The review row writes its acceptance record before the Stuck that routes to the fix row (`burlerreview.go:598-623`), so the issue's second question has no defect on the review side.
- Holistic, merge danger: the `two-way` door holds. The new `gate_retired` key is `omitempty`, rewrites keep it through `internal/state` under PATTERN-tolerant-records, and an older binary ignores it.
- Holistic, test economy: the regression is an extra assertion inside the existing table test, not a new test, and the changed-review row's second call pins the unchanged refusal. That fits the rule.
