---
round: 2
focus:
  - "internal/loomcli/circling.go `circlingVerb` and `grantExtraRound`: when `--extra-round` records the segment's grant and the continue is then refused (wrong `--in-scope` id, already decided, cap check), what state is left, and does the refusal text and a retry with `--extra-round` still lead the arbiter to a working continue?"
  - "internal/shedarbiter/rulings.go `rulingPrecondition` and the `## Your rulings` section of contracts/stencils/loom/loom-template-arbiter.md: are rulings admitted only where the task's scope is closed and the escalation is a decision cause or a round whose extra round was granted, as the amended board entry asks, and do the code and the stencil agree?"
  - "internal/loomengine/arbiter.go `SettleEventDraft` and `SettlementEventDraft`: does a test pin the actor `arbiter` and the `lym-settle` class for an arbiter call, and the absence of that class for a call that is not the arbiter's?"
  - "internal/shedarbiter/call_test.go `TestSeam_JudgeRulings` and `RulingNotes` in internal/shedarbiter/rulings.go: would the test fail if two rulings of one escalation shared a note slug?"
  - "internal/arbiterstop/extraround.go `AwaitsOperator`, internal/arbiterstop/budget.go `RuleBudget` and internal/shedarbiter/rulings.go `extraRoundReading`: is a grant matched to its own generation and round, given a carried grant and a Bouncer clear path that re-seeds a generation from round 1?"
  - "internal/shedadapters/capgrant.go `RecordHardCapGrant`: after a failed write or close following the exclusive create, can a retry record the grant again?"
  - "contracts/stencils/loom/loom-template-discussion.md, darn-template-write.md, darn-fragment-make-change.md and contracts/orchrole/orch-role.md: do they treat a `Decision for <slug>:` board note filed as an arbiter ruling differently from a parent decision, and does the orch role state what the arbiter may now do at full, including the extra round past the hard cap?"
---

Entries name where to look and the question to settle; each stands on its own.
