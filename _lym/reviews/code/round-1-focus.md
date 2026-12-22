---
round: 1
focus:
  - "Rows after Describe: JudgeRulingRow (internal/loomcore/rulingrow.go) matches only the Describe row. Settle what a ruling does at each later row, Finalize included, against the Goal's operator rule and its naming of PR-Review, and whether the new spec bullet, help text, doc.go and docs/overview.md all describe the behaviour the code has there."
  - "Rows and states at Describe: settle whether every recipe that runs the Describe engine, and every way a run can stand at it (running, stopped, paused, halted), reaches the row check in decisionRuleVerb with the row name it compares against."
  - "Ways forward that lead to the verb: trace every refusal, stencil, spec section and orchrole text that sends a caller to `lym loom decision rule` (decisionWayScopeClosed, parent-review answer, the run parent's escalation steps), and settle whether any can reach it at Describe and leave the caller with a way that is refused or misleading."
  - "The orch's instructions on rulings: the Goal asks that they say the same in one place. Settle whether the text an orch actually reads carries the Describe rule, and whether contracts/specs/loom-run-calls-spec.md agrees with itself and with contracts/orchrole/ on it."
  - "A --no-change record: settle whether skipping the notice also leaves the verb's output, its notice-length check and the test cases consistent with the Goal's 'recorded without a notice to Describe or Describe-Review', and whether any other path later tells those agents to act on the recorded ruling."
---

Seeded from the Goal in the decision record and the single commit in range (ae95df219).
The record's Scope, Decisions and Acceptance criteria sections are empty, so the Goal is the answer key.
