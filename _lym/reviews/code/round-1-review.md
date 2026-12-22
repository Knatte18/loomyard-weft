---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/ruling.go:143
    summary: "At a hardener run's Describe row the open-scope refusal comes before the row check, so the caller is sent to `lym loom decision add`, which notifies the Describe agents, instead of to a new task, and --no-change has no way through"
    fix: "In decisionRuleVerb, move the `row := loomcore.JudgeRulingRow(currentRow, loomshed.NameDescribe, in.noChange)` call and its refusal to directly after currentRow is set, before deps.scopeClosed is read, and change the open-scope condition from `if !closed` to `if !closed && row.Notify`, so a --no-change call at Describe is recorded whatever the recipe's scope answers. In the same change, say in the verb's doc comment and in the `rule` help text that the open-scope refusal does not apply at the Describe row (the help sentence is `It refuses while the scope is open, where \"decision add\" records the call`). Extend TestDecisionRuleVerb with one row: row Describe, openScope true, no flag, wantErr the same Describe refusal text the row DescribeRefusesACallThatMayAskForAChange holds; and set openScope true on a second Describe row with noChange true, finding D2 and wantSilent true. Add no top-level test."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/decision.go:104
    summary: "Two refusals reachable at Describe, `decision add`/`replace` on a closed scope and a late `parent-review answer`, still send the caller to a bare `lym loom decision rule`, which now refuses there"
    fix: "In decisionWayScopeClosed (internal/loomcli/decision.go:104) add, before `; nothing was written`, the clause `; at the Describe row \"lym loom decision rule\" takes only a call that asks for no change, with --no-change, and a change to the work is a board note for a new task`. Append the same clause to the end of the string parentReviewWayDecision returns (internal/loomcli/parentreview.go:159). Appending keeps the text the decisionWay constant of TestParentReviewAnswerVerb quotes unbroken, so that constant needs no edit. Add no test."
---

# Code review, round 1

The change does what the Goal asks on the arras, darn, sampler and tapestry recipes.
Describe refuses with a board note as the way forward, `--no-change` records silently, and PR-Review is untouched.
I ran `TestJudgeRulingRow` and `TestDecisionRuleVerb` through the gate at tier 0, and both passed.

### [MEDIUM] A hardener run at Describe is still sent to `decision add`

**Location:** `internal/loomcli/ruling.go:143`

**Issue:** The Goal sets the rule by row: at Describe, `decision rule` refuses and names a new task.
The hardener recipe has a Describe row (`contracts/recipes/hardener-recipe.yaml:167`), but its only review segment is `Harden-Review`.
`scopeClosedAt` (`internal/loomcli/decision.go:292`) therefore finds no Code-Review Bouncer row and answers that the scope is open.
The verb then refuses at line 143, before the new row check at line 146,
with the way forward `record the call with "lym loom decision add", which the run's agents act on as a decision`.
That verb notifies the live Describe agents of a change they cannot make, which is the defect the entry reports.
A call with `--no-change` meets the same refusal, so the way through is missing too.
Moving the row check alone would not be enough:
the flagged call would then fall through to the open-scope refusal, which is why the fix also changes that condition.

### [LOW] Two ways forward lead to a refusal at Describe

**Location:** `internal/loomcli/decision.go:104`

**Issue:** `decision add` and `replace` at Describe are refused through `scopeClosedRefusal`,
whose text says to record the call with `lym loom decision rule`.
An answer to a Code-Review ask that arrives after the run moved on gets the same advice from `internal/loomcli/parentreview.go:159`.
Followed as written, both lead to the new refusal.
The caller is not stranded, since that refusal names the board note and the flag, but the first text costs a refused call.

## Focus answers

- **Rows after Describe:** not a defect.
  PR-Review takes and notifies a ruling as before, and its session may commit fixes.
  At Finalize the scope is outside the closed span, so `decision rule` refuses and names `decision add`, as it did before the diff.
  The spec says so in the paragraph after its bullets.
  The spec bullet, help text, `doc.go` and `docs/overview.md` match the code at these rows.
- **Rows and states at Describe:** every recipe names the row `Describe`, and the check reads only the current row, so a paused or halted run gets the same answer.
  The hardener recipe never reaches the check, which is F1.
- **Ways forward that lead to the verb:** F2 names the two that can be reached at Describe.
  The Bouncer's, Darn-Write's and Finalize's texts fire at other rows.
- **The orch's instructions:** not a defect.
  The rule stands once, in the run-calls spec, and `contracts/orchrole/role-run-calls.md` sends the orch to `lym loom call-rules`, which prints it.
  A copy under `contracts/orchrole` would break `PATTERN-one-job-text`.
- **A `--no-change` record:** not a defect.
  The output keeps `notified` and `notice_errors` as empty lists, and the notice-length check is skipped because no notice is sent.
  The Describe stencils send their agents to the record's `## Goal` and open risks, never to its rulings.

## Rejected

- The affected-set lens said the test constant at `internal/loomcli/parentreview_test.go:58` must change with F2: a clause appended at the end leaves the quoted text intact.
