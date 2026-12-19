```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record, which is the only answer key.

**Decisions.** The record has no `Added after Discussion` entries. Its goal points, from the board entry's `## What to do`:
- **G1:** re-measure a package that is slightly over its allowance, and fail it only when the repeated samples stay over.
- **G2:** or give the allowance a noise floor, an absolute CPU-seconds slack added to the ratio.
- **G3:** say in the halt note which of the two applies, so the operator can tell a real rise from noise.

**Changes and what they trace to:**
- **C1** — `internal/gatecli/ratchet.go:46-49,118,140`: `cpuSlackSeconds` replaces `cpuFloorSeconds`, and the CPU allowance becomes `base*cpuFactor + cpuSlackSeconds`. Traces to G2.
- **C2** — `ratchet.go:179,197-201,216` (`confirmed` sets `Repeated`), `internal/gateslot/budgetrecord.go:95-97` (the `CostOverrun.Repeated` field) and `budgetrecord.go:192-199` (`CostFindingLine` wording). Traces to G3; the finding line is what `loomshed/verifygate.go:389` quotes into the halt note.
- **C3** — doc statements of the rule: `budgetdoc.go:62-63,74`, `gateslot/doc.go:228-229`, `gateslot/config.go:60`, `template.yaml:8`, `pattern/PATTERN-test-speed.md:367-369`. Forced by C1 and C2, since they make these stale.
- **C4** — `budget_test.go:310-388`: the figures move from 7 to 8, `Repeated` is asserted, and one case is renamed "unrepeated". Forced by C1 and C2.
- **C5** — `budget_test.go:330-335`: a new case with 6.1 s inside the slack. Traces to G2 as its test.

**Decisions and what builds them:**
- **G1:** no change in the diff. The re-run-before-fail mechanism was already in place at the base (`budget.go:251-262`, `ratchet.go` `confirmed`), and the entry offers G1 and G2 as alternatives ("Or"). No finding.
- **G2:** C1, with C3–C5 supporting it.
- **G3:** C2, which builds it only in part. See F1.

**Findings**

**F1** — LOW, scope.
- **Location:** `internal/gateslot/budgetrecord.go:193-199` (`CostFindingLine`).
- **Summary:** G3 asks the halt note to say which of the two remedies applies. The line now says whether the re-run repeated the rise, but never says the allowance already includes a second of noise slack. The "allows" figure from `RisesText` folds the slack in without naming it, so an operator reading "past the 44.8 a baseline of 29.2 allows" can't see that noise was already allowed for.
- **Evidence:** board entry `_lym/discussion/decision-record.md:39`; `budgetrecord.go:194-199`; `budgetrecord.go:210-212`.
- **Fix:** have the CPU rise's text, or the finding line, name the slack.

I found no unrequested scope: every hunk traces to G2 or G3, or is forced by one that does.

Tool calls: none. Everything was already in my inherited context.
