```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** These come from the board entry under `## Goal`. The record has no `Added after Discussion` entries.
- **G1.** Find out how the fix row decides that a round has an accepted review after a goto or a resume, and remove the abnormal "round 1 has no accepted review" halt the issue reports.
- **G2.** Find out whether a review routed Stuck to the fix row is recorded as accepted for that round.

**Changes, each mapped to a decision.**
- **C1, the mark is written.** `GateRetired` is added to `roundSnapshot` (`roundsnapshot.go:38`), and `markGateRetired` is called from the gate-failed branch of `fixedExit` (`burlerfix.go:251-255`, `:512`). Traces to G1.
- **C2, the hand-on.** In `Call`, a round that has no accepted review but carries the mark is handed on as a BudgetExempt Stuck with an empty Path (`burlerfix.go:260-267`, `:342-348`). Traces to G1.
- **C3, the mark is cleared.** The mark is reset together with the `DecisionsRouted` write when a fix starts (`burlerfix.go:381`). Traces to G1: without it a stale mark would outlive the round, so C1 forces it.
- **C4, docs.** The `BurlerFixProducer` type doc (`:40-41`), the docs of `Call` and `fixedExit`, the `roundsnapshot.go` file header and type doc, and `doc.go:151-158`. Forced by C1–C3, which made these texts stale.
- **C5, the test.** A second `Call` was added to `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`, along with its doc comment and the file header (`burlerfix_test.go:582-590`, `:403-404`, `:102`). Forced by C2, and it is the regression check the bug fix needs.

**Decisions, each mapped to the changes that build it.**
- **G1:** C1, C2 and C3, with C4 and C5 forced by them. The commit carries a `Root-Cause:` trailer.
- **G2:** no code change, and none is needed. The summary claims a review the review row hands on always has its acceptance record (`_lym/landing/summary.md:10`). The code bears this out: `acceptedExit` writes the acceptance record before it returns the Stuck that routes to the fix row, and a failed write is a hard error with nothing routed (`internal/shedadapters/burlerreview.go:598-604`, `:623`). G2 asked for an investigation, and the summary records its answer.

**Findings:** none. Every hunk traces to G1 or is a doc or test edit that a traced change forces. No decision is left unbuilt, and no hunk is unrequested scope.

**Tool calls:**
1. `grep` for `writeAcceptance` and `return shedengine.Stuck` in `burlerreview.go`: my context lacked the review row's accepted exit, which I needed to check G2.
2. `Read` of `burlerreview.go:555-624`: to confirm that the acceptance record is written before the routed Stuck, for G2.

I created no throwaway repositories.
