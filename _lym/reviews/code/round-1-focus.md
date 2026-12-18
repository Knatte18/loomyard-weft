---
round: 1
focus:
  - "Scope against the answer key (decision record Goal): the diff only touches the fixer-report rewrite demand and the Finalize way forward. Does anything land for the other asks: stop at the first sighting of a budget-only failure with one halt kind before any bounce or review round (Code-Bouncer -> Code-Burler-Review -> Code-Burler-Fix), and not blocking landing on packages the run did not change? Check whether existing code already covers them or the diff misses a call site."
  - "internal/burlerengine/engine.go repairReportBeforeGate: does a budget-only gate result actually set GateResult.Terminal on every path that reaches Code-Burler-Fix? Settle where Terminal is set for budget-only failures and whether the new skip applies to that case."
  - "internal/landingshed/verifygate.go verdict and gotoResumeStep: is the producer row the right target for `lym loom goto --to`? Does it match the row name the goal gives (Finalize), and do other callers of BudgetAdvice or BudgetStop outside this site (grep for them) also need the goto-and-resume wording?"
  - "internal/verifytree/verify.go BudgetAdviceReturning: the string has two sentence parts, 'send the run back' and then the returnStep. Does the landing message read coherently, with no duplicated 'resume' or 'send the run back'? Does the test's expected substring match what the code builds?"
  - "Tests still check what they say: the new terminal-stop case in fix_test.go compares a struct with !=. Is GateResult comparable? Does the verifygate_test change check the new wording only, and is a changed test left unrun?"
  - "Comment and doc compliance: doc.go and the verifygate.go and engine.go comments follow the repository's one-sentence-per-line convention and describe the new behavior accurately."
---

Seed focus drawn from the diff against the decision record, which has an empty Scope/Decisions/Acceptance section. The record's Goal lists three asks. The diff addresses only the fixer-report demand and the Finalize way-forward wording, so scope coverage of the halt routing is the main question.
